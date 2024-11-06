# Delayed SwitchOver

## SwitchOver와 FailOver의 이해
- SwitchOver: 복제 기능에서 replGroup 내 Master와 Slave 간의 역할 전환
- FailOver: replGroup의 Master 노드 중단 시 Slave 노드가 Master로 자동 승격되는 과정

Java Client는 위 두 동작을 감지하면 아래의 두 가지 동작을 수행해야 합니다.

- 기존 replGroup의 Old Master가 보유한 모든 Operation 인스턴스(input, write, read 큐의 모든 연산)를 New Master로 전달합니다.
- MemcachedReplicaGroup 내의 캐시 노드의 Role을 변경합니다.

## 배경
Java Client는 두 가지 방식으로 SwitchOver를 감지합니다:
1. 서버로부터의 직접 응답 (`SWITCHOVER`, `REPL_SLAVE`)
2. ZooKeeper(ZK)로부터의 이벤트

서버로부터 직접 응답은 아래와 같은 경우로 나뉘어 구분됩니다.

`SWITCHOVER`의 경우는 현재 해당 그룹이 캐시 서버 내에서 switch-over 진행 중일 때 발생하고
`REPL_SLAVE`는 Master인줄 알고 연산을 보낸 캐시 노드가 이미 Switch-Over 되어 Slave로 변경 되었을 때 발생합니다.

직접 응답을 받은 경우 연산을 보낸 노드가 이미 Slave이거나 Switch-Over가 진행 중이기에 해당 연산이 캐시 노드에 반영되지 않습니다.

즉, 멱등하지 않은 연산 또한 캐시 서버에 반영 되지 않기에 아래의 문제가 발생하지 않습니다.

그러나 ZK 이벤트를 통해 SwitchOver를 감지할 때는 다음과 같은 문제가 발생할 수 있습니다.

예를 들어, Old Master의 Read 큐에 멱등하지 않은 연산(예: incr)이 존재하는 경우, 이미 서버에 적용된 연산이 New Master로 이동하여 중복 적용되는 문제가 발생할 수 있습니다. 이러한 문제를 해결하기 위해 Delayed SwitchOver를 구현하였습니다.

관련 이슈: https://github.com/naver/arcus-java-client/issues/233

## 동작 원리
Delayed SwitchOver는 특정 조건을 만족하는 ReplicationGroup을 대상으로 작동합니다. MemcachedConnection 내의 DelayedSwitchoverGroups 클래스가 이러한 그룹들을 관리하며, 내부적으로 SortedSet<Long, MemcachedReplicaGroup> 자료구조를 사용합니다.

Map의 Key(Long 타입)는 해당 Group이 Map에 추가된 시점을 기록하며, IO 스레드가 이 시간값을 현재 시간과 비교하여 delayedSwitchOver의 실행 여부를 결정합니다.

### SwitchOver 실행 조건
IO 스레드는 50ms를 기준으로 다음과 같이 동작합니다:
1. 50ms 내에 서버로부터 (`SWITCHOVER`, `REPL_SLAVE`) 응답 수신 시: 모든 연산을 포함하여 SwitchOver 수행
2. 50ms 내에 서버로부터 (`SWITCHOVER`, `REPL_SLAVE`) 응답 없을 시: 멱등한 연산만 New Master로 이관

### SwitchOver 작업 구성
SwitchOver는 두 가지 주요 작업으로 구성됩니다:
1. ChangeRole: MemcachedGroup 내 Master와 Slave 간 역할 교체
2. MoveOperation: Old Master의 Operation을 New Master로 이관 (비멱등 연산은 취소 가능)

서버로부터 `SWITCHOVER` 또는 `REPL_SLAVE` 응답을 받아 OperationStatus가 MOVING 상태가 되면, 비멱등 연산을 포함한 전체 SwitchOver가 진행됩니다. 50ms 내 응답이 없으면 비멱등 연산을 취소하고 SwitchOver를 수행합니다.

### 즉시 SwitchOver 실행 조건
delayed SwitchOver 로직에 의해 50ms 만큼의 대기를 한 뒤 SwitchOver를 진행할 경우 Operation 객체의 타임아웃을 유발 할 수도 있습니다.

이러한 단점을 완화하기 위해 즉시 SwitchOver가 가능한 아래의 두 가지 경우에서는 50ms만큼의 delay를 시키지 않고 곧바로 SwtichOver 작업을 수행합니다.

1. Old Master의 ReadQ가 비어있는 경우 : 캐시 서버에 write된 연산이 없기 때문에 비멱등 연산 포함하여 Switch Over 가능합니다.
2. Old Master가 QueueReconnect 작업을 수행하는 경우 : QueueReconnect 로직내에서 failureMode가 redistribute로 설정 되었을 경우 Reconnect 대상이 되는 캐시노드가 가진 연산들이 다음 순서의 캐시 노드에 추가됩니다. 이러한 동작으로 인해 비멱등 연산이 캐시 서버에 반영될 수 있기에 비멱등 연산을 취소하고 Switch Over 진행합니다.

관련 이슈: https://github.com/naver/arcus-java-client/issues/471