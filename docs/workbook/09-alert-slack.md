# 알림 · Slack

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

- DB1 백업 알림은 DB1 31장 · 40쪽과 같음.

## 0. 이 파트로 만드는 것

- 수집이 끝나거나, Backend 서비스가 죽거나, 복제본 세트 rs0 에 장애가 생기면 Slack 으로 메시지를보냅니다.
- 보내는 일은 DB2 · Backend · DB1 세 서버가 하고, webhook 주소는 각 서버의 /root/.slack_webhook(권한 600) 파일에만 둡니다.

```text
알림 이름           보내는    언제
                서버
연결확인 시험 메 DB2 · B slack-notify.sh test 연결확인 을 손으로 실행했을 때
시지        ackend
API 수집 성공 /     DB2    tour-collect.service 가 끝났을 때 — 성공이면 OnSuccess, 실패면 OnFailure
실패 (14-2)
Backend 서비스     Backend tour-backend.service 가 failed 가 됐을 때 (60초 안에 5번 실패)
다운 (14-4)
DB2 Cluster 장   Backend 1분마다 감시해 지난번과 달라졌을 때만 — rs0 멤버 응답 없음 · 복귀, PRIMARY 변
애 · 해결 (14-             경 · 없음 · 선출, Backend → DB1 · DB2 연결 끊김 · 복구, Backend API 응답 없
5)                      음 · 복구
DB1 백업 알림       DB1    물리 증분 백업(화~금 12:00) · 전체 백업(월 12:00) 서비스가 끝났을 때 — 성공이
(14-6)                 면 OnSuccess, 실패면 OnFailure
```

14-1. DB2 연동

- DB2 에 webhook 주소를 저장하고 알림 스크립트 slack-notify.sh 를 만듭니다.

```bash
# ── ① 수집이 끝났는지 확인 ──
# 서버를 확인한다
[root@dbserver2 ~]# hostname
```

> 프롬프트가 [root@dbserver2 ~] 인지 확인

```bash
# 수집 서비스 상태를 본다
[root@dbserver2 ~]# systemctl show -p ActiveState,Result tour-collect.service
```

> inactive / success 여야 진행한다. activating 이면 끝날 때까지 기다린다

```bash
# ── ② Slack 연결 확인 + webhook 주소 저장 ──
# Slack 서버에 닿는지 본다
[root@dbserver2 ~]# curl -sS -m 5 -o /dev/null -w '%{http_code}\n' https://hooks.slack.com
```

> 000 이 아니면 된다

```bash
# webhook 주소를 권한 600 파일로 저장한다
[root@dbserver2 ~]# ( umask 077; read -rsp 'Slack Webhook URL 붙여넣기: ' SLACK_URL; echo; printf '%s\n' "$SLACK_URL" > /root/.slack_webhook )
```

> 물음이 나오면 발급받은 webhook 주소를 붙여 넣는다. 화면에는 보이지 않는다

```bash
# 저장됐는지 확인한다
[root@dbserver2 ~]# ls -l /root/.slack_webhook
[root@dbserver2 ~]# grep -c '^https://hooks.slack.com/services/' /root/.slack_webhook
```

> -rw------- root 이고, 형식이 맞으면 1

```bash
# ── ③ 알림 스크립트 (cat 부터 EOF 까지 통째로 붙여 넣는다) ──
# /usr/local/sbin/slack-notify.sh 를 만든다
[root@dbserver2 ~]# cat > /usr/local/sbin/slack-notify.sh <<'EOF'
#!/bin/bash
# Slack 알림: slack-notify.sh <ok|fail|test> <이름> [추가 메시지]
# <이름>이 systemd 서비스(확장자 없이)이면
# 그 서비스의 시작·종료 시각, 결과, 마지막 로그 8줄을 붙인다.
set -u
STATUS="${1:-test}"; NAME="${2:-test}"; EXTRA="${3:-}"
URL_FILE=/root/.slack_webhook
if [ ! -s "$URL_FILE" ]; then
   echo "Slack 주소 파일 없음: $URL_FILE" >&2; exit 1
fi
HOST=$(hostname -s)
case "$STATUS" in
   ok)    HEAD="✅ [$HOST] $NAME 성공" ;;
   fail) HEAD="🚨 [$HOST] $NAME 실패" ;;
   *)     HEAD="🔔 [$HOST] $NAME 시험 메시지" ;;
esac
UNIT="$NAME.service"
LOADED=$(systemctl show -p LoadState --value "$UNIT" 2>/dev/null)
if [ "$LOADED" = "loaded" ]; then
   START=$(systemctl show -p ExecMainStartTimestamp --value "$UNIT")
   END=$(systemctl show -p ExecMainExitTimestamp --value "$UNIT")
   RESULT=$(systemctl show -p Result --value "$UNIT")
   INV=$(systemctl show -p InvocationID --value "$UNIT")
   LOG=$(journalctl _SYSTEMD_INVOCATION_ID="$INV" -n 8 --no-pager -o cat \
          2>/dev/null | cut -c1-180)
   BODY="시작: $START
종료: $END (결과: $RESULT)"
   if [ -n "$LOG" ]; then
      BODY="$BODY
마지막 로그:
$LOG"
   fi
else
   BODY="시각: $(date '+%F %T')"
fi
if [ -n "$EXTRA" ]; then
   BODY="$BODY
$EXTRA"
fi
JSON=$(printf '%s\n%s' "$HEAD" "$BODY" \
   | python3 -c 'import json,sys; print(json.dumps({"text": sys.stdin.read()}))')
CODE=$(printf '%s' "$JSON" \
   | curl -sS -m 10 -o /dev/null -w '%{http_code}' \
        -H 'Content-Type: application/json' --data @- "$(cat "$URL_FILE")")
echo "Slack 응답: $CODE"
[ "$CODE" = "200" ]
EOF
```

> webhook 주소는 스크립트에 적지 않고 /root/.slack_webhook 에서 읽는다

```bash
# root 만 실행하게 권한을 주고, 문법을 검사하고, md5 를 기록한다
[root@dbserver2 ~]# chmod 700 /usr/local/sbin/slack-notify.sh
[root@dbserver2 ~]# bash -n /usr/local/sbin/slack-notify.sh
[root@dbserver2 ~]# md5sum /usr/local/sbin/slack-notify.sh
```

> 문법 검사는 출력이 없으면 정상

```bash
# 시험 메시지를 보낸다
[root@dbserver2 ~]# /usr/local/sbin/slack-notify.sh test 연결확인
```

> 「Slack 응답: 200」이 나오고 Slack 에 [dbserver2] 연결확인 시험 메시지가 오면 성공

14-2. DB2 API 수집 알림

- 수집 서비스(tour-collect.service)가 끝나면 성공 · 실패에 따라 알림 서비스가 실행되게 연결합니다.
- 원래 서비스 파일은 고치지 않고 덧붙임 설정 파일 하나만 더합니다.

```bash
# ── ① 알림 서비스 2개 (성공용 · 실패용, %i = 알릴 서비스 이름) ──
# 성공 알림 서비스를 만든다
[root@dbserver2 ~]# cat > /etc/systemd/system/slack-notify-ok@.service <<'EOF'
[Unit]
Description=Slack 알림 (성공): %i
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/slack-notify.sh ok %i
EOF
# 실패 알림 서비스를 만든다
[root@dbserver2 ~]# cat > /etc/systemd/system/slack-notify-fail@.service <<'EOF'
[Unit]
Description=Slack 알림 (실패): %i
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/slack-notify.sh fail %i
EOF
# ── ② 수집 서비스에 연결 ──
# 덧붙임 설정 파일을 하나 추가한다
[root@dbserver2 ~]# mkdir -p /etc/systemd/system/tour-collect.service.d
[root@dbserver2 ~]# cat > /etc/systemd/system/tour-collect.service.d/slack.conf <<'EOF'
[Unit]
OnSuccess=slack-notify-ok@%N.service
OnFailure=slack-notify-fail@%N.service
EOF
# systemd 에 반영한다
[root@dbserver2 ~]# systemctl daemon-reload
# 연결됐는지 확인한다
[root@dbserver2 ~]# systemctl show -p OnSuccess,OnFailure tour-collect.service
```

> 두 줄 모두 tour-collect 이름이 들어가 있으면 성공

```bash
# 원래 서비스 파일이 그대로인지 본다
[root@dbserver2 ~]# md5sum /etc/systemd/system/tour-collect.service
```

> md5 가 12장 · 98쪽 기록(7b001cf7…)과 같아야 한다

```bash
# ── ③ 미리보기 ──
# 오늘 00:10 수집 기록으로 알림을 1회 보낸다
[root@dbserver2 ~]# systemctl start slack-notify-ok@tour-collect.service
```

> 수집은 다시 돌지 않는다

```bash
# 알림 서비스 기록을 본다
[root@dbserver2 ~]# journalctl -u slack-notify-ok@tour-collect.service -n 3 --no-pager
```

> 「Slack 응답: 200」이면 성공

14-3. Backend 연동

- Backend 에도 webhook 주소를 저장하고, 알림 스크립트는 DB2 것을 그대로 복사해 옵니다.

```bash
# ── ① Slack 연결 확인 ──
# 서버를 확인한다
[root@backendserver ~]# hostname
```

> 프롬프트가 [root@backendserver ...] 인지 확인

```bash
# Slack 서버에 닿는지 본다
[root@backendserver ~]# curl -sS -m 5 -o /dev/null -w '%{http_code}\n' https://hooks.slack.com
```

> 000 이 아니면 된다. Backend NAT 가 켜져 있어야 한다

```bash
# ── ② webhook 주소 저장 ──
# webhook 주소를 권한 600 파일로 저장한다
[root@backendserver ~]# ( umask 077; read -rsp 'Slack Webhook URL 붙여넣기: ' SLACK_URL; echo; printf '%s\n' "$SLACK_URL" > /root/.slack_webhook )
```

> 물음이 나오면 발급받은 webhook 주소를 붙여 넣는다. 화면에는 보이지 않는다

```bash
# 저장됐는지 확인한다
[root@backendserver ~]# ls -l /root/.slack_webhook
[root@backendserver ~]# grep -c '^https://hooks.slack.com/services/' /root/.slack_webhook
```

> -rw------- root 이고, 형식이 맞으면 1

```bash
# ── ③ DB2 에서 알림 스크립트 복사 ──
# DB2 의 slack-notify.sh 를 복사해 온다
[root@backendserver ~]# scp root@10.10.56.103:/usr/local/sbin/slack-notify.sh /usr/local/sbin/slack-notify.sh
```

> DB2 root 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# root 만 실행하게 권한을 주고 md5 를 본다
[root@backendserver ~]# chmod 700 /usr/local/sbin/slack-notify.sh
[root@backendserver ~]# md5sum /usr/local/sbin/slack-notify.sh
```

> DB2 와 같은 17e5880ff32d3fd74f97501575c34902 이어야 한다

```bash
# 시험 메시지를 보낸다
[root@backendserver ~]# /usr/local/sbin/slack-notify.sh test 연결확인
```

> 「Slack 응답: 200」이 나오고 Slack 에 [backendserver] 연결확인 시험 메시지가 오면 성공

14-4. Backend 서비스 다운 알림

- tour-backend.service 가 실패(failed)하면 알림이 가게 연결합니다.
- 성공 알림은 연결하지 않고, 서비스 파일도 그대로 둡니다.
- 뒤에 「60초 안에 5번 실패하면 failed」 조건을 보탰습니다.

```bash
# ── ① 알림 서비스 2개 (DB2 와 같은 내용) ──
# 성공 알림 서비스를 만든다
[root@backendserver ~]# cat > /etc/systemd/system/slack-notify-ok@.service <<'EOF'
[Unit]
Description=Slack 알림 (성공): %i
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/slack-notify.sh ok %i
EOF
# 실패 알림 서비스를 만든다
[root@backendserver ~]# cat > /etc/systemd/system/slack-notify-fail@.service <<'EOF'
[Unit]
Description=Slack 알림 (실패): %i
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/slack-notify.sh fail %i
EOF
# ── ② tour-backend 에 실패 알림만 연결 ──
# 덧붙임 설정 파일을 하나 추가한다
[root@backendserver ~]# mkdir -p /etc/systemd/system/tour-backend.service.d
[root@backendserver ~]# cat > /etc/systemd/system/tour-backend.service.d/slack.conf <<'EOF'[Unit]OnFailure=slack-notify-fail@%N.service
EOF
# systemd 에 반영한다
[root@backendserver ~]# systemctl daemon-reload
```

> 실행 중인 Backend 는 재시작되지 않는다

```bash
# 연결과 서비스 상태를 확인한다
[root@backendserver ~]# systemctl show -p OnFailure,Restart,RestartUSec,StartLimitBurst,StartLimitIntervalUSec tour-backend.service
[root@backendserver ~]# systemctl is-active tour-backend
[root@backendserver ~]# curl -s http://127.0.0.1:8000/health; echo
```

> OnFailure 에 tour-backend 이름이 있고, 서비스는 계속 active 이면 성공

```bash
# ── ③ 미리보기 ──
# 실패 알림 모양을 1회 보낸다
[root@backendserver ~]# systemctl start slack-notify-fail@tour-backend.service
```

> 서비스는 멈추지 않는다

```bash
# 알림 서비스 기록을 본다
[root@backendserver ~]# journalctl -u slack-notify-fail@tour-backend.service -n 3 --no-pager
```

> 「Slack 응답: 200」이면 성공

```bash
# ── 보완: 60초 안에 5번 실패하면 failed → 알림 ──
# 덧붙임 설정 파일을 다시 만든다 (시작 제한 두 줄 추가)
[root@backendserver ~]# cat > /etc/systemd/system/tour-backend.service.d/slack.conf <<'EOF'[Unit]OnFailure=slack-notify-fail@%N.serviceStartLimitIntervalSec=60StartLimitBurst=5
EOF
# 반영한다
[root@backendserver ~]# systemctl daemon-reload
```

> 실행 중인 Backend 는 재시작되지 않는다

```bash
# 확인한다
[root@backendserver ~]# systemctl show -p OnFailure,StartLimitBurst,StartLimitIntervalUSec tour-backend.service
[root@backendserver ~]# systemctl is-active tour-backend
```

> StartLimitIntervalUSec=1min, StartLimitBurst=5 이면 성공

14-5. DB2 Cluster 장애 해결 알림

- Backend 에서 감시 스크립트 /usr/local/sbin/tour-watch.py 를 1분마다 돌려, 복제본 세트 rs0 ·DB 연결 · Backend API 상태가 지난번과 달라졌을 때만 Slack 으로 알립니다.
- tour-watch.py 는 60줄을 넘어 전문을 넣지 않았습니다.
- 하는 일: rs0 멤버 세 대(dbserver2 · dbserver2rs2 · dbserver2rs3)의 역할과 Backend /health(http://127.0.0.1:8000/health) 를 읽어 지금 상태를 만들고, 지난번 상태(/var/lib/tour-watch/state.json)와 비교해 바뀐 것만 보냅니다.
- webhook 주소는 /root/.slack_webhook 에서 읽습니다. 실행 파이썬은 /opt/tour-
backend/venv/bin/python (pymongo 사용).

- member_state(host): hello 명령(로그인 불필요)으로 그 서버 하나의 역할을 봅니다 — PRIMARY /SECONDARY / OTHER / DOWN. 기다리는 시간 3초.
- health: Backend /health 로 API 가 살아 있는지, DB1(mariadb) · DB2(mongodb) 연결이 되는지 봅니다.
- collect: 위 둘을 합치고 PRIMARY 가 누구인지 더합니다.
- compare(old, new): 바뀐 점을 문장으로 만듭니다 — Backend API 응답 없음 · 복구, Backend →DB1(MariaDB) · DB2(MongoDB rs0) 연결 끊김 · 복구(API 가 응답할 때만 판단), rs0 장애(멤버 응답없음) · 해결(멤버 복귀), rs0 PRIMARY 없음(쓰기 불가) · 선출 · 변경.
- snapshot(s): 「현재: 멤버별 역할 | Backend · DB1 · DB2 상태」 한 줄을 만듭니다.
- send(text): Slack 으로 보냅니다.
- main: 상태 파일이 없으면 「감시 시작」을 보내고, 있으면 비교한 결과를 보냅니다. API 가 응답하지 않으면 DB 상태는 지난번 값을 유지합니다. 보내기에 실패하면 상태를 저장하지 않고 1로 끝내 1분 뒤 같은 알림을 다시 시도합니다.

```bash
# ── ① 감시 스크립트 ──
# /usr/local/sbin/tour-watch.py 를 만든다 (cat 부터 EOF 까지 통째로 붙여 넣는다)
[root@backendserver ~]# cat > /usr/local/sbin/tour-watch.py <<'EOF'
  >
EOF
# root 만 실행하게 권한을 주고, 문법을 검사하고, md5 를 기록한다
[root@backendserver ~]# chmod 700 /usr/local/sbin/tour-watch.py
[root@backendserver ~]# /opt/tour-backend/venv/bin/python -m py_compile /usr/local/sbin/tour-watch.py
[root@backendserver ~]# md5sum /usr/local/sbin/tour-watch.py
```

> 문법 검사는 출력이 없으면 정상

```bash
# ── ② 손으로 1회 실행 ──
# 처음 실행한다
[root@backendserver ~]# /usr/local/sbin/tour-watch.py; echo "exit=$?"
```

> Slack 에 「감시 시작」이 오면 성공

```bash
# 저장된 상태 파일을 본다
[root@backendserver ~]# cat /var/lib/tour-watch/state.json; echo
# 한 번 더 실행한다
[root@backendserver ~]# /usr/local/sbin/tour-watch.py; echo "exit=$?"
```

> 변화가 없으므로 보내지 않아야 한다

```bash
# ── ③ 서비스 + 1분 타이머 ──
# 감시 서비스를 만든다
[root@backendserver ~]# cat > /etc/systemd/system/tour-watch.service <<'EOF'
[Unit]
Description=14-5 감시: DB2 클러스터 + DB 연결 -> Slack
After=network-online.target tour-backend.service
Wants=network-online.target
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/tour-watch.py
TimeoutStartSec=50
Nice=10
EOF
# 1분 타이머를 만든다
[root@backendserver ~]# cat > /etc/systemd/system/tour-watch.timer <<'EOF'
[Unit]
Description=14-5 감시 1분마다
[Timer]
OnBootSec=1min
OnUnitActiveSec=1min
AccuracySec=5s
[Install]
WantedBy=timers.target
EOF
# 반영하고 타이머를 켠다
[root@backendserver ~]# systemctl daemon-reload
[root@backendserver ~]# systemctl enable --now tour-watch.timer
```

> 부팅 때도 자동으로 켜진다

```bash
# ── ④ 타이머 동작 확인 ──
# 70초 기다린 뒤 타이머와 실행 기록을 본다
[root@backendserver ~]# sleep 70
[root@backendserver ~]# systemctl list-timers tour-watch.timer --no-pager
[root@backendserver ~]# journalctl -u tour-watch.service -n 6 --no-pager
```

14-6. DB1 백업 알림

- 전문은 파트 3 DB1 31장 · 40쪽에 있습니다.
- 여기는 작업서의 순서만 적습니다.
- 복제 상태 알림(106 에서 1분마다, 🚨 MariaDB복제 실패 / ✅ 성공)은 DB1 34장 · 53쪽에 있습니다.

```text
순    어디    할 일                                                                   DB1 31장 · 40
서    서                                                                           쪽
①    db1   백업 서비스 확인 (U=backup-xb-inc, Type=oneshot · Restart 없음, 타이머 다음         1)
           실행 시각)
②    db1   backup_xb.sh 수정 — 실패면 exit 1, 결과 줄 tee -a                             2)
③    db1   Slack 연결 확인(302) + Webhook URL 저장(권한 600)                             1) · 3)
④    db1   알림 스크립트를 DB2 에서 복사, md5 17e5880ff32d3fd74f97501575c34902 확인,          3)
           시험 메시지
⑤    db1   알림 서비스 2개 (slack-notify-ok@ · slack-notify-fail@)                     4)
⑥    db1   증분 + 전체 백업 서비스에 slack.conf 연결                                         4) · 6)
⑦    db1   시험 : 실패 미리 보기 → 실제 증분 1회                                              5)
```

> 결과 (2026-11-12) : 🔔 12:06 연결확인 수신 / 🚨 실패 미리 보기 수신 (12:00 백업 값 표시) /✅ 12:10 실제 증분 백업 성공 수신, 마지막 로그에 OK inc … (6.7M)

> 전체 백업 알림은 월요일(11-16) 12:00 첫 알림 예정

> 되돌리기 (알림만 끄기, 백업은 그대로) : rm -f /etc/systemd/system/backup-xb-*.service.d/slack.conf && systemctl daemon-reload

테스트 (알림 시험)

- 알림이 실제로 오는지 장애를 일부러 내서 봅니다.

### 1) DB2 수집 완료 알림

```bash
# 서버를 확인한다
[root@dbserver2 ~]# hostname
# 수집 · 백업이 지금 돌고 있지 않은지
[root@dbserver2 ~]# systemctl show -p ActiveState --value tour-collect.service tour-backup.service
```

> 둘 다 inactive

```bash
# 오늘 12:10 수집 결과 + 끝난 시각
[root@dbserver2 ~]# systemctl show -p Result,ExecMainExitTimestamp tour-collect.service
```

> success 여야 한다

```bash
# 오늘 수집 알림 기록
[root@dbserver2 ~]# journalctl -u slack-notify-ok@tour-collect.service -u slack-notify-fail@tour-collect.service --since today --no-pager | grep -E 'Starting|Slack 응답'
```

> 12시대에 「Slack 응답: 200」 이 있어야 한다

### 2) Backend 서비스 다운 알림

```bash
# 서버를 확인한다
[root@backendserver ~]# hostname
# 실패 알림 미리 보기 보내기 (서비스는 그대로 돌아감)
[root@backendserver ~]# systemctl start slack-notify-fail@tour-backend.service
[root@backendserver ~]# journalctl -u slack-notify-fail@tour-backend.service -n 1 --no-pager-o cat
# Backend 는 계속 정상인지
[root@backendserver ~]# systemctl is-active tour-backend
[root@backendserver ~]# curl -s http://127.0.0.1:8000/health; echo
# 감시 타이머 (3) · 4) 의 알림을 보내는 쪽)
[root@backendserver ~]# systemctl list-timers tour-watch.timer --no-pager
```

> NEXT 가 1분 안이어야 한다

```bash
# 감시가 본 지금 상태
[root@backendserver ~]# cat /var/lib/tour-watch/state.json; echo
# 방금 미리 보기의 Slack 응답
[root@backendserver ~]# journalctl -u slack-notify-fail@tour-backend.service -n 3 --no-pager-o cat | grep 'Slack 응답'
```

> 200 이어야 한다

### 3) DB2 Cluster 장애 및 해결 알림

```bash
# 서버를 확인한다
[root@dbserver2 ~]# hostname
# 장애 발생 : 시각 기록 + mongod 멈춤 + 확인
[root@dbserver2 ~]# date +%T; systemctl stop mongod; systemctl is-active mongod
```

> inactive

```bash
# 80초 기다림
[root@dbserver2 ~]# sleep 80
```

> 이 사이에 Slack 🚨 장애 + 🔄 PRIMARY 변경이 와야 한다

```bash
# 복구 : 시각 기록 + mongod 켬 + 확인
[root@dbserver2 ~]# date +%T; systemctl start mongod; systemctl is-active mongod
```

> active

```bash
# 100초 기다림
[root@dbserver2 ~]# sleep 100
```

> 이 사이에 Slack ✅ 해결 + 🔄 PRIMARY 변경(→ dbserver2)이 와야 한다

```bash
# DB2 가 다시 PRIMARY 인지 (-p 는 맨 끝, 비밀번호는 직접 입력)
[root@dbserver2 ~]# mongosh --quiet --host 127.0.0.1 --authenticationDatabase admin --eval
'rs.status().members.forEach(m => print(m.name, "|", m.stateStr))' -u root -p
# DB2 에서 나가기 → Backend 로
[root@dbserver2 ~]# exit
# 감시가 보낸 알림 모아 보기
[root@backendserver ~]# journalctl -u tour-watch.service --since "-10min" --no-pager -o cat| grep -E '보냄|실패'
[root@backendserver ~]# cat /var/lib/tour-watch/state.json; echo
```

### 4) DB1 장애 및 복구 알림

- 14-5 감시(tour-watch)의 「Backend → DB1 연결 끊김 · 복구」 알림을 봅니다.

```bash
# 서버를 확인한다
[root@dbserver1 ~]# hostname
# MariaDB 서비스 이름 확인 (보통 mariadb)
[root@dbserver1 ~]# systemctl list-units --type=service --no-pager | grep -i -E 'mariadb|mysql'
# 멈춤 → 90초 기다림 → 다시 켬
[root@dbserver1 ~]# date +%T; systemctl stop mariadb; sleep 90; date +%T; systemctl start mariadb; systemctl is-active mariadb
```

> 이 사이에 Slack 🚨 끊김, 켠 뒤 1분 안에 ✅ 복구

```bash
# DB1 에서 나가기 → Backend 로
[root@dbserver1 ~]# exit
# 1분쯤 기다린 뒤 : 감시가 보낸 알림 + 지금 상태
[root@backendserver ~]# journalctl -u tour-watch.service --since "-5min" --no-pager -o cat |grep -E '보냄|실패'
[root@backendserver ~]# cat /var/lib/tour-watch/state.json; echo
[root@backendserver ~]# curl -s http://127.0.0.1:8000/health; echo
```

> 자동 전환(DB1 33장 · 45쪽)이 들어간 뒤에는 Master 를 멈춰도 Backend 가 106 으로 넘어가 이 알림이 「DB1 ok」 로 보일 수 있다. DB1 장애는 106 복제 알림(🚨 MariaDB복제 실패)으로 본다 → DB1 34장 · 53쪽

### 5) DB1 백업 알림

```bash
# 서버를 확인한다
[root@dbserver1 ~]# hostname
# DB1 에 만든 알림 연결 찾기 : slack.conf 가 붙은 서비스 이름
[root@dbserver1 ~]# ls /etc/systemd/system/*.service.d/slack.conf
# 찾은 서비스 이름을 변수 U 에 (.service 빼고)
[root@dbserver1 ~]# U=$(ls /etc/systemd/system/*.service.d/slack.conf | sed -E 's#.*/(.+)\.service\.d/slack\.conf#\1#'); echo "U=$U"
# 연결 상태 + 알림 스크립트가 같은 파일인지
[root@dbserver1 ~]# systemctl show -p OnSuccess,OnFailure,Type "$U.service"
[root@dbserver1 ~]# md5sum /usr/local/sbin/slack-notify.sh
```

> 17e5880ff32d3fd74f97501575c34902

```bash
# 백업 타이머 다음 실행 시각
[root@dbserver1 ~]# systemctl list-timers --all --no-pager | grep -i "$U"
# 실패 알림 미리 보기 (백업은 안 돎)
[root@dbserver1 ~]# systemctl start "slack-notify-fail@$U.service"
[root@dbserver1 ~]# journalctl -u "slack-notify-fail@$U.service" -n 3 --no-pager -o cat | grep 'Slack 응답'
# 실제 백업 1회 → 끝나면 성공 알림 (증분이라 보통 짧음, 끝날 때까지 기다림)
[root@dbserver1 ~]# date +%T; systemctl start "$U.service"; date +%T
[root@dbserver1 ~]# systemctl show -p Result --value "$U.service"
[root@dbserver1 ~]# journalctl -u "slack-notify-ok@$U.service" -n 3 --no-pager -o cat | grep'Slack 응답'
```

## 15. 부하테스트

- 부하테스트는 파트 10 에 있습니다.
