# HighTrafficLabs

많은 요청이 한꺼번에 몰릴 때 생기는 문제를 직접 만들고 풀어 보는 백엔드 프로젝트 공간입니다.
[혼자 개발](https://github.com/seunggulee1007)하고 있으며, 지금은 선착순 티켓 예매 서비스 **[Flash Ticket](https://github.com/HighTrafficLabs/flash-ticket)** 을 만들고 있습니다.

## Flash Ticket

티켓 오픈 순간 요청이 몰려도 재고보다 많이 팔리지 않게 하는 것이 목표입니다.

`Java 25` `Spring Boot 4` `PostgreSQL` `Redis` `Testcontainers`

### 진행 상황

| 단계 | 내용 | 상태 |
|---|---|---|
| 이벤트 | 등록·조회 API, 상세 조회 Redis 캐시 | 구현 |
| 재고 | 비관적 락으로 차감·복원 | 구현 |
| 대기열 | Redis 대기열, 순번 조회, SSE로 상태 전달 | 구현 |
| 예매 | 좌석 임시 홀드, 멱등성 키로 중복 요청 차단 | 예정 |
| 주문·결제 | 주문 확정, 결제 상태 관리 | 예정 |
| 후처리·부하 테스트 | Kafka 비동기 처리, k6 측정 | 예정 |

아직 부하 테스트 전이라 처리량 수치는 없습니다. 대기열을 통과한 사용자만 예매하도록 연결하는 작업은 예매 단계에서 진행합니다.

### 어떻게 풀었나

**재고보다 많이 팔리는 문제**

재고 행을 `SELECT ... FOR UPDATE`로 잠그고 차감합니다. Redis 분산 락도 검토했지만, DB 트랜잭션이 실패했을 때 락 해제까지 따로 관리해야 해서 DB 락을 골랐습니다. 대신 락을 잡는 동안 DB 커넥션을 점유합니다.

재고 100장에 200개 스레드가 동시에 차감을 요청해 정확히 100건만 성공하는 것을 [테스트](https://github.com/HighTrafficLabs/flash-ticket/blob/main/src/test/java/com/flashticket/adapter/out/persistence/inventory/InventoryConcurrencyTest.java)로 확인했습니다.

**오픈 순간 요청이 몰리는 문제**

Redis Sorted Set에 들어온 순서대로 줄을 세우고, 스케줄러가 정해진 인원씩 통과시킵니다. 같은 사용자가 다시 요청해도 대기 순번은 바뀌지 않습니다.

지금은 스케줄러를 서버 한 대에서만 돌리는 것을 전제로 합니다. 서버를 늘리려면 스케줄러 중복 실행부터 막아야 합니다.

### 더 보기

- [설계 결정 기록(ADR)](https://github.com/HighTrafficLabs/flash-ticket/blob/main/docs/ADR.md): 무엇을 골랐고 무엇을 포기했는지
- [작업 계획](https://github.com/HighTrafficLabs/flash-ticket/blob/main/docs/WORK_PLAN.md): 단계별 작업과 남은 일
