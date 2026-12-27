# 05 · Backend 자동 전환과 장애 전환 시험

팀 워크북의 DB1 · MariaDB 파트에서 옮긴 작업 기록입니다. `#` 줄은 바로 아래 명령이 하는 일, 인용 줄은 성공 기준과 이유입니다. IP는 실제 값이 아니고 비밀번호는 `<자리표시>`입니다. PDF에서 옮겨서 줄바꿈이 어색한 곳이 있습니다.

## Backend 자동 전환 + 장애 전환 시험 (DB1 장애 때 106 으로 접속)

```text
상황         Backend 가 읽는 곳                         복제 상태
평소         Master .102                            Master 의 변경이 Slave 로 계속 복사됨
Master 장   Slave .106 — Backend 가 자동으로 변경         멈춤 (Slave 가 Master 에 10초마다 다시 붙으려고 시
애                                                 도)
```

```text
상황         Backend 가 읽는 곳                           복제 상태
Master 복   Master .102 — Backend 가 자동으로 되돌          자동으로 다시 이어짐
구          림
```

### 개념 + 방식 선택 (33-1)

> 목표 : 마스터(DB1, 102)가 죽어도 서비스(검색 · 상세)가 멈추지 않게 (복제만으로는 부족)
> 방식 : DB 서버끼리 역할을 바꾸는 「승격」이 아니라, Backend 가 접속할 주소를 스스로 고르는 방식
>   평소      : Backend → DB1(102)
>   DB1 장애 : Backend → 106 (자동). 106 은 Slave · read_only 그대로 (승격 X, keepalived X)
>   DB1 복구 : Backend → DB1(102) 로 자동 복귀
> 이 방식을 고른 이유
>   - 106 을 승격하면 DB1 이 살아났을 때 둘 다 마스터가 되는 문제(되돌리기 어려움)가 생김
>   - 우리 서비스는 조회(SELECT)만 하므로 장애 중에도 Slave 로 충분 (검색 때 DB1 에 쓰지 않음)
>   - 바꾸는 곳이 Backend 파일 3개뿐이고, 원래대로 돌리기 쉬움
> 한계 : 장애 중에는 조회만 가능 (106 은 read_only)
> 사용 판 : Rocky Linux 10.2 / MariaDB 10.11.18 / Python 3.12.15 / PyMySQL 1.2.3 / FastAPI 0.162.0

### 사전 확인 + 원본 백업 (Backend 101, 33-2)

```bash
# 작업 폴더로 이동한다
[root@backendserver ~]# cd /opt/tour-backend
# 바꿀 파일 3개의 원본을 백업한다 (-p : 소유자 · 권한 · 시간 유지)
[root@backendserver tour-backend]# cp -p .env .env.bak_20261113
[root@backendserver tour-backend]# cp -p config/settings.py config/settings.py.bak_20261113
[root@backendserver tour-backend]# cp -p db/mariadb.py db/mariadb.py.bak_20261113
[root@backendserver tour-backend]# ls -l .env.bak_20261113 config/settings.py.bak_20261113 db/mariadb.py.bak_20261113
# Backend → 106 의 3306 포트 연결을 확인한다
[root@backendserver tour-backend]# timeout 3 bash -c '</dev/tcp/10.10.56.106/3306' && echo"3306 OPEN" || echo "3306 CLOSED"
```

> 3306 OPEN 이면 정상
> tour_reader 계정은 32장 3) · 44쪽 에서 DB1 백업으로 옮겨져 106 에도 이미 있다

```bash
# 다른 파일이 mariadb.py 의 어떤 함수를 쓰는지 확인한다 → 새 코드에도 같은 함수가 있어야 한다
[root@backendserver tour-backend]# grep -rn "mariadb" --include=*.py . | grep -v venv | grep-v "^./db/mariadb.py"
```

> services/search.py → fetch_all · fetch_one / api/routes/health.py → ping

### 설정 두 줄 추가 (.env · config/settings.py, 33-3)

```bash
# .env 3번째 줄에 예비(Slave) 주소를 더한다
[root@backendserver tour-backend]# vi .env
  > MARIADB_REPLICA_HOST=10.10.56.106
[root@backendserver tour-backend]# grep -n REPLICA .env
```

> 3:MARIADB_REPLICA_HOST=10.10.56.106

```bash
# config/settings.py 24번째 줄 (mariadb_host 아래) 에 설정 항목을 더한다
[root@backendserver tour-backend]# vi config/settings.py
  >     mariadb_replica_host: str | None = None
```

> .env 의 MARIADB_REPLICA_HOST 가 자동으로 연결된다 (대문자 이름 = 소문자 변수)
> 값이 없으면 None = 예전처럼 DB1 만 사용 (안전한 기본값)

```bash
[root@backendserver tour-backend]# grep -n replica_host config/settings.py
```

> 24:    mariadb_replica_host: str | None = None

```bash
# 새 코드가 쓰는 접속 대기 시간 설정이 있는지 확인한다
[root@backendserver tour-backend]# grep -n "db_timeout" config/settings.py
```

> 41:    db_timeout: int = Field(default=3, ge=1, le=30)   → 접속 대기 최대 3초

> .env 의 다른 줄(DB 계정 · 비밀번호 등)은 이 워크북에 적지 않는다. 바꾸는 줄은 위 한 줄뿐이다

### db/mariadb.py 교체 — 자동 전환 코드 (33-4)

> 동작 규칙
>  ① 접속할 때마다 Master(102) 먼저 시도
>  ② 실패하면 바로 Slave(106) 로 접속 + 로그 [MariaDB 전환] master → slave
>  ③ 실패 후 10초 동안은 Master 를 건너뛰고 바로 106 (매번 실패를 기다리지 않게)
>  ④ 10초가 지나면 Master 를 다시 시도 → 성공하면 [MariaDB 전환] slave → master
> 주의 : 한 번에 붙여 넣으면 터미널에서 잘린다 → 3블록으로 나눠서 (cat > / cat >> / cat >>)
>       붙여 넣은 뒤 ls -l(날짜 · 크기) · grep · tail 로 실제로 바뀌었는지 꼭 확인 (9) ①)

```bash
# 새 파일을 쓴다 (비밀번호는 코드에 없고 .env 에서 읽는다)
[root@backendserver tour-backend]# cat > db/mariadb.py <<'EOF'
  > # DB1(MariaDB) 연결과 조회를 담당하는 모듈
  > # 2026-11-13 변경: Master(.102) 접속 실패 시 Slave(.106)로 자동 전환, 10초 뒤 Master 재시도
  > from collections.abc import Iterator
  > from contextlib import contextmanager
  > import logging
  > import threading
  > import time
  > from typing import Any
  >
  > import pymysql
  > from pymysql.cursors import DictCursor
  >
  > from config.settings import get_settings
  > from db import DBConnectionError
  >
  > # 조회 1건이 결과를 돌려줄 때까지 기다리는 최대 시간(초)
  > QUERY_TIMEOUT = 10
  > # Master 접속이 실패한 뒤, 다시 Master를 시도하기까지 기다리는 시간(초)
  > PRIMARY_RETRY_AFTER = 10
  >
  > # uvicorn 로그로 출력 → journalctl -u tour-backend 에서 보임
  > logger = logging.getLogger("uvicorn.error")
  >
  > # 전환 상태 (여러 요청이 동시에 와도 안전하게 lock 사용)
  > _lock = threading.Lock()
  > _primary_down_until = 0.0   # 이 시각(time.monotonic) 전까지는 Master를 건너뜀
  > _current = "master"         # 지금 쓰는 서버 (바뀔 때만 로그 출력)
  >
  >
  > def _is_connection_problem(e: Exception) -> bool:
  >     """조회 중에 난 오류가 '연결 문제'인지 판단한다."""
  >     if isinstance(e, pymysql.err.InterfaceError):
  >         return True
  >     # 오류 번호 2000번대 = 클라이언트 쪽 연결 문제 (2003 접속 불가, 2006·2013 연결 끊김)
  >     if isinstance(e, pymysql.err.OperationalError) and e.args and isinstance(e.args[0],
  int):
  >         return 2000 <= e.args[0] < 3000
  >     # 없는 테이블·SQL 문법 오류 등은 코드 문제이므로 연결 문제가 아님
  >     return False
  >
  >
  > def _connect(host: str) -> pymysql.connections.Connection:

>     """지정한 주소의 MariaDB에 접속한다. (Master·Slave 공통)"""
>     s = get_settings()
>     return pymysql.connect(
>         host=host,
>         port=s.mariadb_port,
>         user=s.mariadb_user,
>         password=s.mariadb_password.get_secret_value(),
>         database=s.mariadb_db,
>         charset="utf8mb4",
>         cursorclass=DictCursor,
>         connect_timeout=s.db_timeout, # 접속 대기 최대 시간(초) = 3
>         read_timeout=QUERY_TIMEOUT,
>         autocommit=True,
>     )
>
>
> def _switch_to(name: str, host: str) -> None:
>     """사용 서버가 바뀌었을 때만 로그를 남긴다."""
>     global _current
>     with _lock:
>         if _current != name:
>             logger.warning("[MariaDB 전환] %s → %s (%s)", _current, name, host)
>             _current = name
>
>
> def _open() -> pymysql.connections.Connection:
>     """Master를 먼저 시도하고, 실패하면 Slave로 접속한다."""
>     global _primary_down_until
>     s = get_settings()
>     replica = s.mariadb_replica_host
>
>     # ① Master 시도 (예비 주소가 없거나, 건너뛰는 시간이 끝났을 때)
>     if not replica or time.monotonic() >= _primary_down_until:
>         try:
>             conn = _connect(s.mariadb_host)
>             _switch_to("master", s.mariadb_host)
>             return conn
>         except pymysql.MySQLError as e:
>             if not replica:
>                 raise DBConnectionError(f"MariaDB 연결 실패: {e}") from e
>             with _lock:
>                 _primary_down_until = time.monotonic() + PRIMARY_RETRY_AFTER
>             logger.warning("[MariaDB] Master(%s) 접속 실패: %s", s.mariadb_host, e)
>
>     # ② Slave 접속
>     try:
>         conn = _connect(replica)
>         _switch_to("slave", replica)
>         return conn
>     except pymysql.MySQLError as e:
>         raise DBConnectionError(f"MariaDB 연결 실패 (Master·Slave 모두): {e}") from e
>
>
> @contextmanager

  > def get_connection() -> Iterator[pymysql.connections.Connection]:
  >     """DB1(또는 Slave)에 접속하고, 사용이 끝나면 연결을 닫는다."""
  >     conn = _open()
  >     try:
  >         yield conn
  >     finally:
  >         try:
  >             conn.close()
  >         except pymysql.MySQLError:
  >             pass
  >
  >
  > def _run(sql: str, params: Any, one: bool) -> Any:
  >     """SQL을 실행하고 결과를 돌려준다. (fetch_all, fetch_one 공통)"""
  >     try:
  >         with get_connection() as conn:
  >             with conn.cursor() as cur:
  >                 cur.execute(sql, params)   # 값은 params 로 따로 → SQL 주입 방지
  >                 return cur.fetchone() if one else list(cur.fetchall())
  >     except pymysql.MySQLError as e:
  >         if _is_connection_problem(e):
  >             raise DBConnectionError(f"MariaDB 조회 중 연결 끊김: {e}") from e
  >         raise
  >
  >
  > def fetch_all(sql: str, params: Any = None) -> list[dict]:
  >     return _run(sql, params, one=False)
  >
  >
  > def fetch_one(sql: str, params: Any = None) -> dict | None:
  >     return _run(sql, params, one=True)
  >
  >
  > def ping() -> bool:
  >     """/health 에서 사용 : SELECT 1 이 되면 True"""
  >     try:
  >         fetch_one("SELECT 1 AS ok")
  >         return True
  >     except DBConnectionError:
  >         return False
  > EOF
```

### 반영 확인 + 문법 검사 + 재시작 (33-5)

```bash
# 파일이 실제로 바뀌었는지 본다 (재시작 전에 꼭)
[root@backendserver tour-backend]# ls -l db/mariadb.py
```

> 날짜 Nov 13 (Nov 6 · 3710바이트 그대로면 안 바뀐 것)

```bash
[root@backendserver tour-backend]# grep -c "^def " db/mariadb.py
```

> 9 (함수 9개)

```bash
[root@backendserver tour-backend]# grep -n PRIMARY_RETRY_AFTER db/mariadb.py
```

> 2줄 (19줄 정의 / 86줄 사용)

```bash
[root@backendserver tour-backend]# tail -3 db/mariadb.py
```

> 마지막 줄 return False

```bash
# 문법 검사 : 서비스에 영향 없이 새 코드를 불러와 본다

[root@backendserver tour-backend]# runuser -u tourapp -- venv/bin/python -c "import db.mariadb; print('OK', db.mariadb.PRIMARY_RETRY_AFTER)"
```

> OK 10 이면 성공

```bash
# 재시작하고 확인한다
[root@backendserver tour-backend]# systemctl restart tour-backend
[root@backendserver tour-backend]# sleep 2
[root@backendserver tour-backend]# systemctl is-active tour-backend
```

> active

```bash
[root@backendserver tour-backend]# curl -s localhost:8000/health; echo
```

> {"status":"ok","mariadb":true,"mongodb":true}

```bash
[root@backendserver tour-backend]# journalctl -u tour-backend -n 15 --no-pager
```

> Traceback 없음 / 평소엔 [MariaDB 전환] 로그 없음

### 장애 시험 준비 — 106 상태 + 창 4개 (33-6)

- keepalived + VIP 10.10.56.110 + Slave 자동 승격 구성이 남아 있을 수 있습니다.
- 켜 둔 채 Master 를 멈추면 .106 이 승격되므로 두 서버 모두 꺼져 있어야 합니다.

```bash
# [106 에서] keepalived 가 꺼져 있는지 (안 쓰는 방식이라 꺼져 있어야 결과가 섞이지 않음)
[root@dbserver1backup ~]# systemctl is-active keepalived; systemctl is-enabled keepalived
```

> inactive / disabled

```bash
# [106 에서] 읽기 전용 · 복제 상태
[root@dbserver1backup ~]# mariadb -e "SELECT @@read_only;"
```

> 1

```bash
[root@dbserver1backup ~]# mariadb -e "SHOW SLAVE STATUS\G" | grep -E 'Slave_IO_Running|Slave_SQL_Running|Seconds_Behind_Master|Connect_Retry'
```

> Connect_Retry 10 / Yes / Yes / 0

```text
창 (MobaXterm Split → 4 terminals, 모두 Frontend 경유 ssh)   서버        할 일
왼쪽 위                                                    Frontend 요청 반복문 (7))
오른쪽 위                                                   Backend   journalctl -u tour-backend -f
왼쪽 아래                                                   DB1       systemctl stop / start mariadb
오른쪽 아래                                                  106       SHOW SLAVE STATUS
```

> MultiExec 는 켜지 않는다 (모든 창에 같은 명령이 들어감)

### 장애 시험 — 웹 경로 (2026-11-13 19:47~19:51, 33-7)

```bash
# [Frontend 에서] 브라우저와 같은 경로로 1초마다 요청하고 파일로도 저장한다 (tee)
```

>    /api/health           : 본문의 "mariadb":true 확인 (상태 코드는 항상 200이라 코드만 보면 안 됨)
>    /api/search           : 실제 통합 검색 (DB 실패 시 503)
>    /api/places/db1-f343 : DB1 축제 테이블만 조회하는 상세 → 장애 중 200이면 106 이 응답한 것
>    https + -k : http 는 301 로 https 이동, 실습용 자체 인증서라 확인 건너뜀

```bash
[root@frontend ~]# for i in $(seq 1 300); do
   >   printf '%s %s | search=%s | detail=%s\n' "$(date +%T)" \
   >     "$(curl -sk https://10.10.0.231/api/health)" \
   >     "$(curl -sk -o /dev/null -w '%{http_code}/%{size_download}B' 'https://10.10.0.231/
   api/search')" \
   >     "$(curl -sk -o /dev/null -w '%{http_code}/%{size_download}B' 'https://10.10.0.231/
   api/places/db1-f343')"
   >   sleep 1
   > done | tee /root/web_failover_test2.log
# [DB1 에서] 반복문 시작 20초 뒤 중지 → 약 1~2분 뒤 시작
[root@dbserver1 ~]# systemctl stop mariadb
[root@dbserver1 ~]# systemctl start mariadb

# [106 에서] 중지 후 / 시작 후 각각 복제 상태를 본다
[root@dbserver1backup ~]# mariadb -e "SHOW SLAVE STATUS\G" | grep -E 'Slave_IO_Running|Slave_SQL_Running|Seconds_Behind_Master'
```

> 중지 후 : Connecting / Yes / NULL (DB1 에 10초마다 재연결 시도 중)
> 시작 후 : Yes / Yes / 0
> 브라우저 : DB1 중지 중에 검색 + 축제 상세 화면을 열어서 확인

### 결과 + 성공 판단 근거 (33-8)

```bash
# [Frontend 에서] 실패 줄을 찾는다 → 아래 3개 모두 아무것도 안 나오면 성공
[root@frontend ~]# grep -c . /root/web_failover_test2.log
```

> 188

```bash
[root@frontend ~]# grep -v '"mariadb":true' /root/web_failover_test2.log | head
```

> 없음

```bash
[root@frontend ~]# grep -v 'search=200' /root/web_failover_test2.log | head
```

> 없음

```bash
[root@frontend ~]# grep -v 'detail=200' /root/web_failover_test2.log | head
```

> 없음

```bash
# 장애 구간만 본다
[root@frontend ~]# awk '$1>="19:48:10" && $1<="19:50:10"' /root/web_failover_test2.log
```

> 전부 true / search=200/27233B / detail=200/864B (크기도 평소와 같음)

```bash
# [Backend 에서] 전환 로그
[root@backendserver ~]# journalctl -u tour-backend --since "19:48" --until "19:51" --no-pager | grep MariaDB
  > 19:48:12 [MariaDB] Master(10.10.56.102) 접속 실패: (2003 ... Connection refused)
  > 19:48:12 [MariaDB 전환] master → slave (10.10.56.106)
  > 19:48:22 / 33 / 43 ... 19:49:57 접속 실패 (약 10초 간격 재시도)
  > 19:50:07 [MariaDB 전환] slave → master (10.10.56.102)
```

> 실패한 그 초에 전환, 복구 뒤 자동 복귀
> 요청 출발지 10.10.0.231 → Frontend Nginx 를 거친 실제 웹 경로

```bash
# [DB1 · 106 둘 다] 데이터가 같은지
[root@dbserver1 ~]# mariadb -e "SELECT COUNT(*) FROM tourdb.places;"
[root@dbserver1backup ~]# mariadb -e "SELECT COUNT(*) FROM tourdb.places;"
```

> 둘 다 860

```text
결과                         값
DB1 이 꺼져 있던 시간             약 2분 (19:48:12 ~ 19:50:07)
그동안 보낸 요청                  188번, 실패 0건 (health 본문 · 검색 · DB1 상세 모두 200)
전환 · 복귀                    실패한 그 초에 106 으로, DB1 복구 뒤 자동으로 Master 로
데이터                        places 860 양쪽 같음
```

> 해석 : MariaDB 만 꺼진 경우 Connection refused 로 즉시 거절 → 대기 없이 바로 전환
>      서버 전원 · 네트워크 장애는 응답이 없어 db_timeout 3초 대기 후 전환 (시험 안 함)
>      복귀는 요청이 들어올 때 Master 를 다시 시도하는 방식 (백그라운드 감시 없음)

### 트러블슈팅 (33-9)

```text
증상                    원인                      해결
① mariadb.py 가 _swi 긴 코드를 한 번에 붙여 넣           재시작 전이라 서비스 영향 없음. 백업으로 복구 후 3블록
tch_to 중간에서 끊기고 어 잘림                          으로 나눠 붙여 넣기. 붙여 넣은 뒤 ls -l · grep · tail
끝부분이 한 줄로 뭉개                                  로 확인 (안 바뀐 상태의 문법 검사는 원래 코드를 검사한
짐                                             것)
② localhost /health   health.py 는 DB 가 죽어도    본문 "mariadb":true + 실제 검색 · 상세 API + 웹 경로
응답 코드만 확인             상태 코드를 항상 200 으로        로 확인
```

줌 (DB 상태는 본문으로만)

```text
증상                    원인                        해결
③ curl 결과 301 169B    Frontend Nginx 가 http →   처음부터 https:// + -k
```

https 로 이동시킴

```text
④ 검색 결과에서 db1-        DB1 축제 id 는 db1-f343      아래 grep
id 가 안 찾아짐            처럼 문자가 들어감
⑤ Backend 로그가 재부      /var/log/journal 없음 →     시험 로그를 파일로 저장 → scp 로 Frontend → MobaXter
팅하면 사라짐               로그가 메모리에만                 m SFTP 로 PC
```

```bash
# ① 백업으로 되돌린다
[root@backendserver tour-backend]# cp -p db/mariadb.py.bak_20261113 db/mariadb.py
# ③ http 가 어디로 넘어가는지
[root@frontend ~]# curl -sI 'http://10.10.0.231/api/search' | grep -i location
# ④ 검색 결과의 id 모양
[root@frontend ~]# curl -sk 'https://10.10.0.231/api/search' | grep -o '"id": *"[^"]*"' |head -5
# ⑤ 시험 구간 Backend 로그를 파일로 남긴다
[root@backendserver ~]# journalctl -u tour-backend --since "2026-11-13 19:47" --until "2026-11-13 19:52" --no-pager > /root/failover_test2_backend.log
```

### 증거 보관 + 스냅샷 + 되돌리기 (33-10)

> VirtualBox 스냅샷 : VM 8대 모두 켠 상태로 「자동전환 완료」 (backup 스냅샷 다음)
>   설명 : DB1 자동 전환(.102→.106) 적용, 장애 시험 성공
>   찍는 순서 : DB 서버 먼저 연달아 (db_server1 → db_server1_backup → db_server2 · rs2 · rs3) → backend → frontend → monitoring

```bash
# 되돌리기 : mariadb.py 만 되돌려도 원래 동작 (.env · settings.py 는 남아 있어도 영향 없음)
[root@backendserver ~]# cd /opt/tour-backend
[root@backendserver tour-backend]# cp -p db/mariadb.py.bak_20261113 db/mariadb.py
[root@backendserver tour-backend]# systemctl restart tour-backend
```

### 하지 말아야 할 것

```text
하지 말 것                                                  이유
Master 장애 때 Slave 에서 STOP SLAVE · RESET SLAVE ALL       읽기만 하는 서비스라 필요 없음. 하면 Master 로
· read_only=OFF (승격)                                    되돌리기가 복잡해짐
Slave 에 직접 쓰기 (INSERT · UPDATE · CREATE)                복제가 충돌로 멈춤 (Slave_SQL_Running: No)
server_id 를 두 서버에 같게                                    복제가 동작하지 않음
원본 CSV 다시 적재 · 정제를 Slave 에서                             적재 · 정제는 Master 에서만. Slave 는 자동으로
```

따라옴

### 복제가 이상할 때

```text
증상 (Slave SHOW SLAVE STATUS      원인                       해결
```

\G)

```text
Slave_IO_Running: Connecting,    Master 가 꺼짐 / Master     Master 상태 · 32장 2) · 43쪽 방화벽 확인
Last_IO_Error 에 Can't connect    방화벽에 .106 없음
Last_IO_Error 에 Access denied    repl 계정 · 비밀번호 ·         32장 2) · 43쪽 다시 확인
```

접속 주소 오류

```text
Slave_SQL_Running: No, Last_SQ   Slave 에 직접 쓴 적이 있        32장 3) · 44쪽 부터 다시
L_Error 에 Duplicate entry 등      음 / 출발 위치(GTID) 오
```

류

```text
Last_IO_Error 에 binlog … not     Master binlog 가 지워졌      32장 3) · 44쪽 부터 다시
found                            거나 GTID 가 맞지 않음
```

```text
증상 (Slave SHOW SLAVE STATUS   원인                       해결
```

\G)

```text
Backend 가 Slave 에 못 붙음        Slave 방화벽에 .101 없음       2) 의 3306 OPEN 확인, SELECT user,host FRO
                              / 계정 없음                  M mysql.user; 에 tour_reader@10.10.56.10
```


