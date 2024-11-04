# Delayed SwitchOver
## SwitchOver, FailOver?
- SwitchOver : 복제 기능의 경우 replGroup 단위로 캐시 노드가 구성되고, Group 내의 Master와 Slave 간의 역할이 바뀌는 동작
- FailOver: replGroup의 Master 노드가 중지되었을 경우, Slave 노드 중 하나가 Master 노드로 승격하는 동작

Java Client에서는 위 두 동작을 감지하면 기존 replGroup 내의 Old Master가
가진 모든 Op 인스턴스를 New Master에게 전달해주는 로직을 수행한다.(input,read,write 큐에 있는 모든 연산)

## 배경

Java-Client에서 Switch over를 감지하는 방법 아래의 두 가지이다.

- 서버로부터의 응답 (`SWITCHOVER`, `REPL_SLAVE`)
- ZK로부터의 이벤트 

서버로부터의 응답을 받을 경우 해당 연산이 서버에 반영되지 않아 아래의 문제가 발생하지 않는다.

ZK 이벤트를 통해 SwitchOver를 감지할 때, Old Master의 Read 큐에 멱등하지 않은 연산이 존재하면 해당 연산이 New Master로 이동하여 캐시 서버에 연산이 중복 적용되는 문제가 발생한다. 

예를 들어 incr 연산이 Old Master의 Read 큐에 존재할 경우, 이미 해당 연산은 서버에 적용이 되었다.
이후 New Master에 incr 연산이 그대로 move 될 경우 incr이 두 번 적용되는 문제가 발생한다.

이를 해결하기 위해 Delayed SwitchOver를 구현하였다.

https://github.com/naver/arcus-java-client/issues/233


## 동작
Delayed SwitchOver는 앞선 조건을 만족하는 특정 ReplicationGroup을 대상으로 진행된다.

MemcachedConnection 내의 DelayedSwitchoverGroups 라는 클래스에 의해 대상 그룹들이 관리되며
내부적으로는 SortedSet<Long, MemcachedReplicaGroup> 자료구조를 사용한다.

맵의 Key인 Long 타입의 경우 해당 Group이 Map에 put된 시점을 기록하고 있으며
IO 스레드가 루프를 돌며 delayedSwitchOver의 Long 값과 현재 시간을 비교할 때 사용된다.

IO 스레드가 비교를 통해 50ms가 경과하였을 경우와 그렇지 않은 경우에 대해 아래와 같이 SwitchOver를 진행한다.

- 50ms 내에 서버로부터 응답을 받으면 SwitchOver 작업 수행
- 50ms 동안 응답이 없으면 SwitchOver 작업 수행후 멱등한 Op에 대해서만 Old Master에서 New Master로 이관
- SwitchOver 작업은 ChangeRole과 MoveOperation으로 구성
  - ChangeRole : MemcachdGroup 내에서 Master <-> Slave 간의 Role 교체하는 작업
  - MoveOperation : Old Master가 가진 모든 OP 객체를 New Master에게 옮기는 작업, 멱등하지 않은 연산의 경우 move 대신 cancel 가능


서버로부터의 응답 여부 확인은 OperationStatus가 MOVING일 때 확인되며 이 경우에는 비멱등 연산을 포함하여 SwitchOver를 진행한다.

(OperationStatus가 MOVING으로 바뀌는 것은 서버로부터 `SWITCHOVER`, `REPL_SLAVE`을 응답을 받았을 때 변경된다)

50ms 내 응답이 없으면 비멱등 연산들을 모두 취소 처리하고 SwitchOver 작업을 진행한다.

### IO 스레드가 즉시 SwitchOver를 수행하는 경우

만약 Old Master의 Read 큐에 아무런 연산이 없음에도 delayed switchover 로직에 의해
50ms를 대기하는 문제가 발생한다.

이러한 경우에는 즉시 Switch-over를 실행시켜 delayed switchover에 의하
timeout이 발생하지 않도록 한다.

즉시 Switch over를 진행해도 되는 케이스는 아래 두 가지이다.

- Old Master의 ReadQ가 비어 있을 때 - 비멱등 포함
- Old Master가 QueueReconnect 작업을 수행할 때 - 비멱등 취소
- 관련 이슈 : https://github.com/naver/arcus-java-client/issues/471
