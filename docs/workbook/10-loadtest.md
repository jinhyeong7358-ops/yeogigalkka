# 부하테스트

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

- 기준: Rocky Linux 10.2, Backend 에서 root 로 실행.

## 0. 이 파트로 만드는 것

- Backend 에서 Frontend(Nginx) 를 거쳐 실제 사용과 비슷한 검색 요청을 동시에 많이 보내, 어디가 먼저 막히는지(병목)와 몰렸다가 회복하는지를 봅니다.
- 결과는 단계마다 한 줄로 남고 시각이 찍혀 Grafana(파트 8)에서 같은 구간을 찾을 수 있습니다.

```text
시험       동시 사용자                       보는 것
스트레스     10 → 50 → 100 → 200명 (계단)    CPU 가 계단처럼 오르다 가장 먼저 꽉 차는 서버 = 병목
스파이크     5 → 200 → 5명                 CPU 가 솟았다가 마지막 단계에서 처음 높이로 돌아오면 회복
```

> 표준 라이브러리만 써서 설치할 것이 없다

> 섞기(--mix) : 15% 상세 보기, 70% 지역 지정, 80% 날짜 지정, 20% 키워드 등 실제 사용 조건을 섞는다

> 피할 시간 : DB2 자동 수집 00:10 · 12:10, 백업 03:30 (demo.sh 가 그 시간대면 경고)

1-1. 스크립트 작성

```bash
# 측정 · 시연 스크립트 폴더 (서비스 코드와 분리), 결과 폴더
[root@backendserver ~]# mkdir -p /root/loadtest/results && cd /root/loadtest
# ① 측정 스크립트 (cat 부터 EOF 줄까지 한 번에 붙여 넣기)
[root@backendserver loadtest]# cat > loadtest.py <<'EOF'
#!/usr/bin/env python3
# 관광·축제 통합 검색 부하 테스트 (표준 라이브러리만 사용, 설치 필요 없음)
# 사용 예:
#   python3 loadtest.py --name 부하 --mix -c 50 -t 300                   (일정한 부하)
#   python3 loadtest.py --name 스트레스 --mix --steps 10,50,100,200 -t 240 (단계적으로 늘림)
#   python3 loadtest.py --name 스파이크 --mix --steps 5,200,5 -t 180        (순간 몰림 후 회
복)
# 결과: 단계마다 한 줄 + 전체 한 줄 (시각이 찍혀 Grafana에서 같은 구간을 찾을 수 있음)
# --live: 5초마다 진행 상황을 화면(stderr)에 표시 (시연용, 결과 파일에는 들어가지 않음)
import argparse
import random
import sys
import ssl
import statistics
import threading
import time
import urllib.error
import urllib.request
from collections import Counter
from concurrent.futures import ThreadPoolExecutor
from datetime import date, datetime, timedelta
# 섞기(--mix)에 쓰는 실제 사용 조건
SIDO = ["11", "26", "27", "28", "29", "30", "31", "36", "41", "43", "44", "47", "48", "50","51", "52", "12"]SIGUNGU = ["11110", "11680", "26350", "41135", "41430", "12330", "36110", "50110", "47130","48121"]KEYWORDS = ["한옥", "공원", "축제", "바다", "박물관", "산", "야경", "체험"]DETAIL_IDS = ["db2-1001011", "db2-126508", "db2-1004281", "db1-p251", "db1-f1010"]def mix_path(rnd: random.Random) -> str:"""실제 사용과 비슷하게 조건을 섞은 주소 하나"""r = rnd.random()if r < 0.15:                                   # 15% 상세 보기
        return "/api/places/" + rnd.choice(DETAIL_IDS)
    q = []
    if rnd.random() < 0.7:                         # 70% 지역 지정 (시도 또는 시군구)
        q.append(f"sigungu_code={rnd.choice(SIGUNGU)}" if rnd.random() < 0.4 else f"sido_cod
e={rnd.choice(SIDO)}")
    if rnd.random() < 0.8:                         # 80% 날짜 지정 (오늘부터 0~40일 뒤, 1~5일)
        s = date.today() + timedelta(days=rnd.randint(0, 40))
        q += [f"start_date={s}", f"end_date={s + timedelta(days=rnd.randint(0, 4))}"]
    q.append("category=" + rnd.choice(["all", "all", "place", "festival"]))
    q.append("congestion=" + rnd.choice(["any", "any", "low", "medium"]))
    if rnd.random() < 0.2:                         # 20% 키워드
        q.append("keyword=" + urllib.request.quote(rnd.choice(KEYWORDS)))
    q.append(f"page={rnd.choice([1, 1, 1, 2])}&size=20")
    return "/api/search?" + "&".join(q)
def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--base", default="https://10.10.56.100", help="보낼 곳 (Nginx 경유 기본, 직접은 http://127.0.0.1:8000)")ap.add_argument("--name", default="test", help="시나리오 이름 (결과 줄에 표시)")ap.add_argument("--path", help="한 주소만 반복할 때")ap.add_argument("--mix", action="store_true", help="조건을 섞어서 요청")ap.add_argument("-c", "--concurrency", type=int, default=10, help="동시 사용자 수")ap.add_argument("-t", "--time", type=int, default=60, help="걸어 둘 시간(초)")ap.add_argument("--steps", help="단계별 동시 사용자 수 (예: 10,50,100,200). 시간을 단계 수로 똑같이 나눔")ap.add_argument("--timeout", type=float, default=30)ap.add_argument("--live", action="store_true", help="5초마다 진행 상황 표시")a = ap.parse_args()if not a.path and not a.mix:ap.error("--path 또는 --mix 중 하나가 필요합니다")ctx = ssl._create_unverified_context()   # Frontend 자체 서명 인증서
       lock = threading.Lock()
       stop = threading.Event()
       active = [a.concurrency]                   # 지금 일해야 하는 사용자 수 (단계마다 바뀜)
       step_no = [0]                              # 지금 단계 번호
       lat, codes = {}, {}                        # 단계별 응답 시간 목록, 상태 코드 수
       def user(i):
           rnd = random.Random(i)
           while not stop.is_set():
               if i >= active[0]:                  # 이번 단계에서 쉬는 사용자
                    time.sleep(0.05); continue
               path = mix_path(rnd) if a.mix else a.path
               k = step_no[0]
               t0 = time.perf_counter()
               try:
                    with urllib.request.urlopen(a.base + path, timeout=a.timeout, context=ctx) a
s r:
                       r.read(); code = r.status
               except urllib.error.HTTPError as e:
                   code = e.code
               except Exception as e:
                   code = type(e).__name__
               dt = (time.perf_counter() - t0) * 1000
               with lock:
                   codes.setdefault(k, Counter())[code] += 1
                    if code == 200:
                        lat.setdefault(k, []).append(dt)
      steps = [int(x) for x in a.steps.split(",")] if a.steps else [a.concurrency]
      seconds = a.time / len(steps)
      marks = []                                 # 단계별 (동시 수, 시작, 끝, 걸린 초)
      def live():                                   # 5초마다: 지금 단계, 최근 5초 처리량·실패·95%
응답
           seen_n, seen_l = 0, {}
           while not stop.wait(5):
               with lock:
                   k = step_no[0]
                   n_all = sum(sum(c.values()) for c in codes.values())
                   fail = sum(sum(v for c2, v in c.items() if c2 != 200) for c in codes.values
())
                   ls = lat.get(k, [])
                   recent = ls[seen_l.get(k, 0):]
                   seen_l[k] = len(ls)
               p95 = statistics.quantiles(recent, n=100)[94] if len(recent) >= 2 else 0
               print(f" {datetime.now():%H:%M:%S} {k + 1}/{len(steps)}단계 동시 {active[0]:>3}
명 | "
                      f"최근 5초 초당 {(n_all - seen_n) / 5:6.1f}건 | 95% {p95:6.0f}ms | 누적 실패
{fail}",
                     file=sys.stderr, flush=True)
               seen_n = n_all
      with ThreadPoolExecutor(max_workers=max(steps) + 1) as ex:
          if a.live:
              ex.submit(live)
          for i in range(max(steps)):
              ex.submit(user, i)
          for k, n in enumerate(steps):          # 단계마다 동시 수 바꾸기
              step_no[0], active[0] = k, n
              s0, t0 = datetime.now(), time.perf_counter()
              time.sleep(seconds)
              marks.append((n, s0, datetime.now(), time.perf_counter() - t0))
          stop.set()
    def line(label, n, s0, s1, sec, ls, cs):
        total = sum(cs.values())
        ok = cs.get(200, 0)
        q = statistics.quantiles(ls, n=100) if len(ls) >= 2 else [0] * 99
        print(f"[{label}] {s0:%H:%M:%S}~{s1:%H:%M:%S} 동시 {n}명 {sec:.0f}초 | 요청 {total} |
초당 {total / sec:.1f}건 | "
              f"응답(ms) 평균 {statistics.mean(ls) if ls else 0:.0f} · 50% {q[49]:.0f} · 95%
{q[94]:.0f} · 99% {q[98]:.0f} · 최대 {max(ls) if ls else 0:.0f} | "
              f"실패 {total - ok} ({100 * (total - ok) / total if total else 0:.1f}%) | 코드
{dict(cs)}")
    for k, (n, s0, s1, sec) in enumerate(marks):   # 단계별 결과
        line(f"{a.name} {k + 1}단계" if len(marks) > 1 else a.name, n, s0, s1, sec, lat.get
(k, []), codes.get(k, Counter()))
    if len(marks) > 1:                              # 전체 결과
        all_l = [x for v in lat.values() for x in v]
        all_c = sum(codes.values(), Counter())
        line(f"{a.name} 전체", a.steps, marks[0][1], marks[-1][2], sum(m[3] for m in marks),
all_l, all_c)
if __name__ == "__main__":
    main()
EOF
# ② 시연 스크립트 (cat 부터 EOF 줄까지 한 번에 붙여 넣기)
[root@backendserver loadtest]# cat > demo.sh <<'EOF'
#!/bin/bash
# 부하 테스트 시연 스크립트 (Backend, root)
# 사용법: ./demo.sh [stress|spike|all] [short]
#   stress : 스트레스 테스트 (동시 10 → 50 → 100 → 200명)
#   spike : 스파이크 테스트 (동시 5 → 200 → 5명)
#   all    : 둘 다 (기본값, 사이에 60초 쉼)
#   short : 단계당 30초 (발표 시연용). 생략하면 단계당 60초
# 결과: results/ 폴더에 파일로 저장, 끝에 Grafana에서 볼 시간 범위를 알려 줌
set -u
cd "$(dirname "$0")"
MODE=${1:-all}
STEP=60; [ "${2:-}" = "short" ] && STEP=30
BASE=${BASE:-https://10.10.56.100}          # 부하를 보낼 곳 (기본: Frontend Nginx 경유)
mkdir -p results
line()   { printf '%s\n' "=================================================================
="; }
banner() { echo; line; echo " $1"; line; }
# 0) 시작 전 확인: 서비스 응답, 피해야 할 시간(수집 00:10·12:10, 백업 03:30)
code=$(curl -sk -o /dev/null -w '%{http_code}' "$BASE/api/health")
if [ "$code" != "200" ]; then
     echo "중단: $BASE/api/health 응답이 $code 입니다. 서비스 상태부터 확인하세요."; exit 1fihm=$(date +%H%M)if { [ "$hm" -ge 0005 ] && [ "$hm" -le 0040 ]; } || { [ "$hm" -ge 1205 ] && [ "$hm" -le 1240]; } || { [ "$hm" -ge 0325 ] && [ "$hm" -le 0350 ]; }; thenecho "주의: 지금은 DB2 자동 수집·백업 시간대라 결과가 흔들릴 수 있습니다. (5초 뒤 계속)"; sleep 5firun_stress() {banner "스트레스 테스트: 동시 10 → 50 → 100 → 200명 (단계당 ${STEP}초, 총 $((STEP * 4))초)"echo " Grafana: CPU가 계단처럼 오르다 가장 먼저 꽉 차는 서버 = 병목"python3 loadtest.py --base "$BASE" --name 스트레스 --mix --steps 10,50,100,200 -t $((STEP* 4)) --live \| tee "results/stress_$(date +%Y%m%d_%H%M%S).txt"}run_spike() {banner "스파이크 테스트: 동시 5 → 200 → 5명 (단계당 ${STEP}초, 총 $((STEP * 3))초)"echo " Grafana: CPU가 솟았다가 마지막 단계에서 처음 높이로 돌아오면 회복"python3 loadtest.py --base "$BASE" --name 스파이크 --mix --steps 5,200,5 -t $((STEP * 3))--live \| tee "results/spike_$(date +%Y%m%d_%H%M%S).txt"}START=$(date '+%Y-%m-%d %H:%M:%S')case "$MODE" instress) run_stress ;;spike) run_spike ;;all)    run_stress
            banner "60초 쉬기 (Grafana에서 두 테스트 구간이 나뉘어 보이도록)"
            sleep 60
            run_spike ;;
     *)     echo "사용법: $0 [stress|spike|all] [short]"; exit 1 ;;
esac
END=$(date '+%Y-%m-%d %H:%M:%S')
banner "끝"
echo " Grafana 시간 범위: $START ~ $END"
echo " 결과 파일: $(ls -t results/*.txt | head -n 2 | tr '\n' ' ')"
EOF
# 실행 권한, 파일 확인
[root@backendserver loadtest]# chmod +x demo.sh
[root@backendserver loadtest]# md5sum loadtest.py demo.sh; wc -l loadtest.py demo.sh
[root@backendserver loadtest]# bash -n demo.sh && echo "demo.sh 문법 정상"
# 시험 실행 (아주 짧게, 동시 1~3명)
[root@backendserver loadtest]# python3 loadtest.py --name 시험 --mix --steps 1,3 -t 12 --live
```

> 진행 줄과 결과 줄이 나오면 성공

```bash
# 측정 조건 기록 : Backend 사양, uvicorn 실행 방식
[root@backendserver loadtest]# nproc; free -h | head -2
[root@backendserver loadtest]# systemctl show tour-backend -p ExecStart --no-pager | grep -o'uvicorn[^;]*'
# DB1 동시 접속 한도
[root@backendserver loadtest]# mariadb -h 10.10.56.102 -u tour_reader -p -e "SHOW VARIABLES LIKE 'max_connections'; SHOW STATUS LIKE 'Threads_connected';"
```

> tour_reader 비밀번호는 직접 입력한다

1-2. 스트레스 테스트

```bash
[root@backendserver ~]# cd /root/loadtest
[root@backendserver loadtest]# TS=$(date +%Y%m%d_%H%M%S)
# Backend CPU 기록 시작 (모니터링 서버가 없을 때 대신 기록, 5초마다)
[root@backendserver loadtest]# PID=$(systemctl show -p MainPID --value tour-backend)
[root@backendserver loadtest]# vmstat -t 5 > results/vmstat_stress_$TS.txt &
[root@backendserver loadtest]# top -b -d 5 -p $PID | awk -v p=$PID '$1==p {print strftime("%H:%M:%S"), "uvicorn CPU%", $9, "MEM%", $10; fflush()}' > results/uvicorn_stress_$TS.txt &
# 스트레스 테스트 실행 (발표 시연은 ./demo.sh stress short → 단계당 30초)
[root@backendserver loadtest]# ./demo.sh stress
# CPU 기록 멈추기
[root@backendserver loadtest]# pkill -f "vmstat -t 5"; pkill -f "top -b -d 5"
# uvicorn CPU% 상위 5개
[root@backendserver loadtest]# sort -k4 -n -r results/uvicorn_stress_$TS.txt | head -n 5
```

> 100% 근처면 프로세스 1개가 한계

1-3. 스파이크 테스트

```bash
[root@backendserver ~]# cd /root/loadtest
[root@backendserver loadtest]# TS=$(date +%Y%m%d_%H%M%S)
# Backend CPU 기록 시작 (5초마다)
[root@backendserver loadtest]# PID=$(systemctl show -p MainPID --value tour-backend)
[root@backendserver loadtest]# vmstat -t 5 > results/vmstat_spike_$TS.txt &
[root@backendserver loadtest]# top -b -d 5 -p $PID | awk -v p=$PID '$1==p {print strftime("%H:%M:%S"), "uvicorn CPU%", $9, "MEM%", $10; fflush()}' > results/uvicorn_spike_$TS.txt &
# 스파이크 테스트 실행 (발표 시연은 ./demo.sh spike short → 단계당 30초)
[root@backendserver loadtest]# ./demo.sh spike
# CPU 기록 멈추기
[root@backendserver loadtest]# pkill -f "vmstat -t 5"; pkill -f "top -b -d 5"
# 단계별 uvicorn CPU 흐름
[root@backendserver loadtest]# cat results/uvicorn_spike_$TS.txt
```

> 몰릴 때 오르고 빠지면 내려오면 회복

1-4. 확인 (발표 시연 순서)

```bash
# 다른 SSH 창(PuTTY 세션 하나 더)에서 uvicorn 프로세스의 CPU 를 5초마다 표시 (끝나면 q)
[root@backendserver ~]# top -d 5 -p $(pgrep -f uvicorn | head -n1)
# 부하 테스트 폴더로 이동
[root@backendserver ~]# cd /root/loadtest
[root@backendserver loadtest]# ls -l
```

> demo.sh, loadtest.py, results 가 보이면 맞음

```bash
# 실행 (스트레스 → 60초 쉼 → 스파이크)
[root@backendserver loadtest]# ./demo.sh all
```

> 끝에 「Grafana 시간 범위」가 찍힌다. 그 구간을 Grafana 대시보드에서 본다 (파트 8)

