# 트러블슈팅

---

## 1. EC2 중지/시작 후 앱이 실행되지 않음

### 증상

EC2를 중지(Stop) 후 다시 시작(Start)했는데, API 호출 시 502 Bad Gateway가 반환된다. SSH로 접속하면 EC2 자체는 정상이지만 앱 프로세스가 없다.

### 원인

앱을 `nohup java -jar ...`으로 실행했기 때문에, EC2가 중지되면 OS shutdown signal에 의해 앱이 graceful shutdown된다. EC2를 다시 시작해도 **앱은 자동으로 시작되지 않는다**.

```
# EC2 중지 시 앱 로그
Commencing graceful shutdown. Waiting for active requests to complete
Graceful shutdown complete
concurrency-study-pool - Shutdown completed.
```

### 해결

EC2에 SSH 접속 후 수동으로 앱을 시작한다.

```bash
set -a && source ~/app/app.env && set +a
nohup java -jar ~/app/app.jar > ~/app/app.log 2>&1 &
```

### 근본 대안

systemd 서비스로 등록하면 EC2 재시작 시 앱이 자동으로 시작된다. 다만 이 스터디에서는 각자 다른 브랜치를 수동 배포하는 구조이므로, systemd 등록 대신 `deploy.sh`로 관리하는 것이 더 적합하다고 판단했다.

---

## 2. ElastiCache 백업 복원 시 Redis 연결 실패

### 증상

ElastiCache Redis를 백업에서 복원한 후, 앱에서 `Unable to connect to Redis` 에러가 발생하며 Fail-Open이 발동된다.

```
[IDEMPOTENT] Redis unavailable, fail-open: Unable to connect to Redis
```

EC2에서 Redis 포트(6379)는 열려있는데도 앱에서 연결을 못하는 경우도 있었다.

### 원인

백업 복원으로 새 클러스터를 생성하면, **원본 클러스터의 보안그룹이 자동으로 적용되지 않는다**. 복원 시 캐시 설정 단계에서 보안그룹을 명시적으로 선택하지 않으면 default SG가 적용되어, EC2에서 접근할 수 없다.

또한 복원 옵션에 따라 **전송 중 암호화(TLS)** 또는 **AUTH**가 활성화된 상태로 복원될 수 있다. 원본이 둘 다 비활성화였더라도, 복원 시 기본값이 다를 수 있으므로 확인이 필요하다.

### 해결

1. **보안그룹 확인**: ElastiCache 콘솔 > 클러스터 > 수정 > Security Group에서 `Redis-SG` (EC2-SG로부터 6379 허용) 가 적용되어 있는지 확인. 없으면 추가.

2. **TLS/AUTH 확인**: 전송 중 암호화와 AUTH가 비활성화인지 확인. `application.yml`에 SSL 설정이 없으므로, TLS가 활성화되면 앱에서 연결할 수 없다.

3. **엔드포인트 확인**: 복원된 클러스터의 엔드포인트가 변경되었을 수 있으므로, EC2 `~/app/app.env`의 `REDIS_HOST`를 새 엔드포인트로 업데이트한다.

### 복원 시 체크리스트

| 항목 | 확인 |
|------|------|
| 보안그룹 | Redis-SG 적용 여부 |
| 전송 중 암호화 | 비활성화 여부 |
| AUTH | 비활성화 여부 |
| 서브넷 그룹 | CloudFormation이 생성한 서브넷 그룹 선택 여부 |
| 엔드포인트 | 변경 시 EC2 app.env 업데이트 + 앱 재시작 |

---

## 3. 혼합 트래픽 테스트에서 중복 1건 발생 (evalUserNo=30002)

### 증상

시나리오 3(혼합 트래픽) 테스트에서 evalUserNo=30002에 대해 `NEWBIE_EVAL_HIST`가 2건 생성되었다.

```sql
SELECT EVAL_USER_NO, COUNT(*) AS cnt
FROM NEWBIE_EVAL_HIST WHERE EVAL_USER_NO BETWEEN 30001 AND 30050
GROUP BY EVAL_USER_NO HAVING COUNT(*) > 1;
-- 결과: evalUserNo=30002 → 2건
```

100건 요청 중 99건은 정상 처리되었으나, 1건의 중복이 발생했다.

### 최초 가설과 그 기각

처음에는 TTL(500ms) 만료 경계에서 중복 쌍의 2차 요청이 SET NX에 성공한 것으로 추정했다. 그러나 측정값과 대조한 결과 이 가설은 성립하지 않는다.

| 반증 근거 | 내용 |
|-----------|------|
| **응답 시간** | 시나리오 3의 **최대 응답 시간이 183.45ms** (평균 87.41ms, P95 172.85ms). TTL 500ms의 3분의 1 수준으로, `PROCESSING` 키가 비즈니스 로직 처리 중에 만료될 여지가 없다 |
| **요청 간격** | 중복 쌍의 간격은 `duplicateGapMs=200ms`. 1차가 늦어도 183ms에 완료되며 이때 `SET key {response} PX 500`으로 **TTL이 재설정**되므로, 키는 최소 T+683ms까지 살아 있다. 2차(T+200ms)는 항상 키가 존재하는 구간에 도착한다 |
| **중복 쌍 15개의 실측 거동** | 5쌍 409 + 10쌍 캐시 반환 = **15쌍 전부 정상 차단**. 어느 쌍도 2차가 비즈니스 로직에 진입하지 않았다 |
| **에러 응답 0건** | 95(2xx) + 5(409) = 100. 5xx가 0건이므로 `executeAndCache`의 `catch` → `deleteKeyQuietly` 경로(키 삭제 후 재선점)도 발생하지 않았다 |
| **Redis 정상** | Fail-Open(`RedisConnectionFailureException`) WARN 로그는 00:39~00:45 구간에만 존재. 본 테스트는 01:00 실행 |

즉 **멱등성 계층에서 누수가 발생할 수 있는 모든 경로가 배제된다.** 중복은 멱등성 로직 바깥에서 발생했다.

### 실제 원인 — 서로 다른 키를 가진 두 요청 간의 Check-Then-Act 경쟁

테스트 클라이언트([concurrency-client](https://github.com/backend-archive/concurrency-client))의 `build_mixed_request_plans()`는 중복 쌍용 커서와 일반 요청용 커서를 **각각 독립적으로 0부터** 시작한다.

```python
duplicate_user_no = config.eval_user_no + (duplicate_user_cursor % config.user_pool_size)  # 0부터
normal_user_no    = config.eval_user_no + (normal_user_cursor    % config.user_pool_size)  # 0부터
```

그 결과 **1라운드에서만 중복 쌍 유저(30001, 30002)와 일반 요청 유저(30001~30006)의 범위가 겹친다.** 2라운드 이후로는 `normal_cursor`가 앞서 나가 두 범위가 분리된다(예: 2라운드 중복 쌍 30003·30004 / 일반 30007~30012).

또한 `execute_request_plans()`는 계획 리스트를 `launch_offset` 기준으로 **정렬하지 않고** 순서대로 sleep-until 방식으로 발사한다. 따라서 이미 지나간 오프셋을 가진 계획은 대기 없이 즉시 발사된다. 이를 반영해 1라운드의 실제 발사 시각을 재구성하면:

```
seq  user    계획 offset   실제 발사    유형        Idempotency-Key
 1   30001        0ms         0ms     중복-1차     K1
 2   30001      200ms       200ms     중복-2차     K1
 3   30002        0ms       200ms     중복-1차     K2   ← 이미 지난 오프셋 → 즉시 발사
 4   30002      200ms       200ms     중복-2차     K2
 5   30001        0ms       200ms     일반        U3
 6   30002        0ms       200ms     일반        U4   ← K2와 다른 키!
 7   30003        0ms       200ms     일반        U5
 ...
```

**evalUserNo=30002는 T+200ms에 서로 다른 키를 가진 3건이 동시에 발사된다.**

```
시간축 → (T+200ms, 전부 동시)

[seq3]  key=K2  →  SET NX K2 성공  →  SELECT activeEval → 없음 → INSERT #1 (커밋 ~T+280ms)
[seq4]  key=K2  →  SET NX K2 실패  →  GET → "PROCESSING" → 409          ← 멱등성 정상 동작
[seq6]  key=U4  →  SET NX U4 성공  →  SELECT activeEval → 없음 → INSERT #2  ← 중복!
                     ↑
              K2와 다른 키이므로 멱등성 계층은 개입하지 않음
```

`seq3`와 `seq6`은 **서로 다른 Idempotency-Key**를 가지므로 Redis 키도 다르고, 둘 다 SET NX에 성공해 나란히 비즈니스 로직에 진입한다. 두 요청의 `getNewbieEval()` SELECT가 상대의 INSERT 커밋 이전에 실행되면서 둘 다 "진행 중인 평가 없음"으로 판단했다.

```java
// EvaluateCardService.getNewBieCard() — 잠금 없는 check-then-act
NewbieEvalHist activeEval = newbieEvalHistDsl.getNewbieEval(evalUserNo);  // ← SELECT (락 없음)
if (activeEval != null) { return toResponse(activeEval); }
// ...                                                                    ← 이 구간이 경쟁 윈도우
NewbieEvalHist savedEval = saveNewbieEvalHist(candidate, evalUserNo);     // ← INSERT
```

`getNewbieEval()`은 `FOR UPDATE` 없는 순수 SELECT이고 `NEWBIE_EVAL_HIST`에는 의도적으로 유니크 제약이 없으므로(README 참조), 이 경쟁을 막을 장치가 존재하지 않는다.

### 왜 하필 30002 한 건뿐이었나

전체 100건 중 "동일 시각 + 동일 유저 + 서로 다른 키" 조합은 3개뿐이며, 그중 **해당 유저의 최초 노출과 겹치는 것은 30002 하나**다.

| 시각 | 유저 | 동시 발사 요청 | 중복 INSERT 여부 |
|------|------|---------------|-----------------|
| T+200ms | 30001 | seq2(K1), seq5(U3) | **없음** — 최초 노출인 seq1(K1)이 T+0ms에 단독 발사되어 이미 커밋 완료. seq5는 activeEval을 발견 |
| T+200ms | 30002 | seq3(K2), seq4(K2), **seq6(U4)** | **발생** — 최초 노출 자체가 이 시점. seq3·seq6이 동시에 빈 테이블을 조회 |
| T+4700ms | 30015 | seq92(K77), seq95(U80) | **없음** — 최초 노출인 seq91이 T+4500ms에 커밋 완료. seq95는 activeEval을 발견 |

한 번 평가 카드가 생성되면 `END_YN=false` 상태로 남아 이후 모든 요청이 `activeEval` 분기로 흡수된다. 따라서 **중복은 각 유저의 최초 노출 순간에만 발생 가능**하며, 30002는 그 조건을 만족한 유일한 유저였다.

이 중복은 확률적 우연이 아니라 **테스트 하네스의 유저 배정 로직에 의해 구조적으로 결정된 결과**다.

### 실측과의 교차 검증

재구성한 발사 스케줄은 원인 규명에 사용하지 않은 **네 가지 지표를 독립적으로 예측**하며, AWS 실측값과 전부 일치한다. 모두 스케줄에서 사후적으로 도출된 값이므로, 결과에 맞춰 모델을 조정한 것이 아니다.

| 예측 항목 | 모델 | AWS 실측 | 일치 |
|-----------|------|----------|------|
| 중복 쌍 중 409 응답 | 5쌍 | 5쌍 | O |
| 중복 쌍 중 캐시 응답(200) | 10쌍 | 10쌍 | O |
| 접촉된 distinct 유저 | 50명 (30001~30050) | 30001~30050 | O |
| 총 INSERT 건수 | 51건 | 51건 | O |

**409:캐시 = 5:10 분포의 의미**가 특히 결정적이다. 1~5라운드는 라운드당 중복 쌍이 2개씩 배치되는데, 정렬되지 않은 발사 순서 때문에 **두 번째 쌍은 1차와 2차가 같은 시각에 발사**된다(→ `PROCESSING` → 409). 6~10라운드는 라운드당 쌍이 1개여서 200ms 간격이 유지된다(→ 캐시 반환). 즉 5:10은 발사 스케줄의 구조에서만 도출되는 값이다.

만약 디스패처가 계획을 오프셋 순으로 정렬했다면 15쌍 모두 200ms 간격을 유지했을 것이고, 평균 응답 87ms 기준으로 **409는 0건**이어야 한다. 실측 5건은 이를 배제한다. TTL 가설 역시 이 분포를 설명하지 못한다.

유저 수 50명과 INSERT 51건의 일치는 `userPoolSize=50`, `evalUserNo=30001`, 10라운드×10건, 중복 비율 30%라는 실행 설정을 동시에 확정한다.

### 결론

**Idempotency Key 구현의 결함이 아니다.** 멱등성 계층은 설계된 입력(동일 키)에 대해 15쌍 전부를 100% 차단했다. 중복을 만든 두 요청은 **서로 다른 키**를 가졌고, 이는 패턴 정의상 "서로 다른 요청"이므로 중복 제거 대상이 아니다. 오히려 `result.md`에서 장점으로 정리한 "같은 키 = 재시도, 다른 키 = 새 요청"이라는 성질이 그대로 드러난 사례다.

노출된 것은 두 가지다.

1. **비즈니스 로직의 check-then-act 경쟁** — `SELECT activeEval → INSERT` 구간에 잠금이 없다. 이 시나리오에서 `activeEval` 체크는 순차 요청에 대한 2차 방어선일 뿐(시나리오 5의 D4/D5 참조), **동시 요청에 대해서는 방어선이 아니다.** 시나리오 5는 TTL 만료 후의 *순차* 재진입이었기에 방어에 성공한 것이고, 여기서는 *동시* 진입이었기에 실패했다.
2. **테스트 하네스의 유저 배정 결함** — 중복 쌍 커서와 일반 요청 커서의 범위가 1라운드에서 겹친다. 의도한 시나리오("중복 30% + 일반 70%")와 달리, 같은 유저에게 서로 다른 키의 동시 요청이 섞여 들어갔다.

### 대응 방안

| 방안 | 설명 | 트레이드오프 |
|------|------|-------------|
| **DB 유니크 제약** | `(EVAL_USER_NO, END_YN)` 등 비즈니스 키에 유니크 인덱스를 걸어 최종 방어선으로 사용 | 인덱스 유지 비용. `END_YN=false`가 유저당 1건이라는 제약이 성립해야 함. 본 스터디는 비교 실험을 위해 의도적으로 제외한 상태 |
| **비관적 락 / 조건부 INSERT** | `INSERT ... SELECT ... WHERE NOT EXISTS` 또는 별도 락으로 check-then-act를 원자화 | DB 부하 증가, 트랜잭션 경합 |
| **키 스코프에 유저 포함** | Redis 키를 `idempotency:{evalUserNo}:{key}`가 아닌, 유저 단위 세마포어와 병행 | Idempotency Key의 "재시도 의도 구분" 장점을 일부 포기 |
| **TTL 증가** | ~~`@Idempotent(ttlMillis = 2000)`~~ | **이 케이스에는 무효.** 키가 다르므로 TTL을 아무리 늘려도 차단되지 않는다 |

우선순위는 **DB 유니크 제약**이다. Idempotency Key(요청 단위 중복 차단)와 유니크 제약(자원 단위 중복 차단)은 방어하는 축이 다르므로, 서로를 대체하지 못하고 병행해야 한다.

### 중복 원인 판별 체크리스트

동일 유형의 중복을 진단할 때, 아래 세 축으로 "멱등성 누수"와 "비즈니스 로직 경쟁"을 분리할 수 있다. Phase 2 이후 시나리오에도 그대로 적용한다.

```sql
-- 중복 행의 생성 간격과 선택된 자원 확인
SELECT EVAL_NO, NEWBIE_USER_NO, REG_DATE
FROM NEWBIE_EVAL_HIST WHERE EVAL_USER_NO = ? ORDER BY EVAL_NO;
```

| 판별 축 | 멱등성 누수 | 비즈니스 로직 경쟁 |
|---------|-------------|-------------------|
| 중복 행의 `REG_DATE` 간격 | TTL 이상 (500ms+) | 밀리초 수준 |
| 두 요청의 `Idempotency-Key` | 동일 | 상이 |
| 선택된 `NEWBIE_USER_NO` | — | 서로 다름 (각자 `rand()` 독립 실행 = 동시 진입) |
| 응답 코드 분포 | 5xx 또는 예상 밖 200 | 전부 정상 2xx |

**부하 테스트 설계 시 주의:** 유저 풀을 요청 수보다 작게 잡으면, 같은 유저에게 서로 다른 키의 동시 요청이 섞여 들어간다. 이는 멱등성 검증이 아니라 비즈니스 로직의 동시성 검증이 되므로, 무엇을 측정하려는지에 따라 **유저 배정 범위를 명시적으로 분리**해야 한다.
