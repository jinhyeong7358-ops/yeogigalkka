# 06 · 복제 상태 Slack 알림

팀 워크북의 DB1 · MariaDB 파트에서 옮긴 작업 기록입니다. `#` 줄은 바로 아래 명령이 하는 일, 인용 줄은 성공 기준과 이유입니다. IP는 실제 값이 아니고 비밀번호는 `<자리표시>`입니다. PDF에서 옮겨서 줄바꿈이 어색한 곳이 있습니다.

## 복제 상태 Slack 알림 (106, 1분마다)

- 알림 스크립트는 31장 · 40쪽과 같은 slack-notify.sh, 채널 #tour-alert.

### 배경 + 동작 방식 (34-1)

```text
배경                무엇이 문제인가
① 33장 · 45쪽 자     DB1 이 죽어도 Backend 는 106 에 붙어 「정상」으로 보인다. health 도 mariadb:true, Back
동 전환              end 감시 알림(14-5)도 「DB1 ok」 로 나올 수 있다 → DB1 장애가 안 보임
② 복제가 멈춘 채        106 이 예전 데이터로 응답하게 된다
```

DB1 이 죽으면

- 해결 : 106 에서 1분마다 복제 상태를 보고, 상태가 바뀔 때만 #tour-alert 에 알립니다.

```text
상태           기준                                                 알림
정상           Slave_IO_Running Yes + Slave_SQL_Running Yes + 지   —
```

연 60초 이하

```text
정상 → 이상      위 기준이 깨짐 (DB1 장애 · 복제 멈춤 둘 다)                      🚨 [dbserver1backup] MariaDB복제
```

실패

```text
이상 → 정상      다시 기준을 채움                                          ✅ [dbserver1backup] MariaDB복제
```

성공

```text
같은 상태가       —                                                  보내지 않음 (1분마다 같은 알림이 쌓이
계속                                                              지 않게)
```

### 알림 스크립트 · Webhook 준비 + 시험 메시지 (34-2)

```bash
# [DB1 에서] 알림 스크립트와 Webhook 파일을 106 으로 복사한다 (백업용 SSH 키, -p : 권한 그대로)
[root@dbserver1 ~]# scp -i /root/.ssh/id_backup -p /usr/local/sbin/slack-notify.sh root@10.10.56.106:/usr/local/sbin/
[root@dbserver1 ~]# scp -i /root/.ssh/id_backup -p /root/.slack_webhook root@10.10.56.106:/root/
```

> 106 은 DB2(rs3) 를 복제해 만들어서 두 파일이 이미 있었다 (md5 같음)
> /root/.slack_webhook 안에는 <SLACK_WEBHOOK_URL> 한 줄이 있다. 값은 이 워크북에 적지 않는다

```bash
# [106 에서] 권한과 스크립트가 같은 파일인지 확인한다
[root@dbserver1backup ~]# ls -l /usr/local/sbin/slack-notify.sh /root/.slack_webhook
```

> -rwx------ / -rw------- root

```bash
[root@dbserver1backup ~]# md5sum /usr/local/sbin/slack-notify.sh
```

> 17e5880ff32d3fd74f97501575c34902

```bash
# [106 에서] 인터넷(Slack)에 나갈 수 있는지
[root@dbserver1backup ~]# curl -sS -m 5 -o /dev/null -w '%{http_code}\n' https://hooks.slack.com
```

> 302 → 인터넷 됨

```bash
# [106 에서] 시험 메시지를 보낸다
[root@dbserver1backup ~]# /usr/local/sbin/slack-notify.sh test 연결확인
```

> Slack 응답: 200 / 채널에 🔔 [dbserver1backup] 연결확인 시험 메시지

### 복제 확인 스크립트 /usr/local/bin/repl_check.sh (34-3)

```bash
# [106 에서] 스크립트를 쓴다
[root@dbserver1backup ~]# cat > /usr/local/bin/repl_check.sh <<'EOF'
  > #!/bin/bash

  > # 106 복제 상태 확인 → 상태가 바뀔 때만 Slack 알림 (1분마다 타이머로 실행)
  > STATE=/var/lib/repl_check.state
  > ST=$(mariadb -e "SHOW SLAVE STATUS\G" 2>/dev/null)
  > IO=$(echo "$ST" | awk -F': ' '/ Slave_IO_Running:/{print $2}')
  > SQL=$(echo "$ST" | awk -F': ' '/ Slave_SQL_Running:/{print $2}')
  > LAG=$(echo "$ST" | awk -F': ' '/ Seconds_Behind_Master:/{print $2}')
  > ERR=$(echo "$ST" | awk -F': ' '/ Last_IO_Error:/{print $2}' | cut -c1-120)
  > # 정상 = IO Yes + SQL Yes + 지연 60초 이하
  > if [ "$IO" = Yes ] && [ "$SQL" = Yes ] && [[ "$LAG" =~ ^[0-9]+$ ]] && [ "$LAG" -le 60 ];
  then NOW=OK; else NOW=BAD; fi
  > PREV=$(cat $STATE 2>/dev/null || echo OK)
  > MSG="IO=${IO:-?} SQL=${SQL:-?} 지연=${LAG:-?}초 ${ERR}"
  > echo "$(date '+%F %T') $NOW $MSG"
  > # 상태가 바뀌었을 때만 알림, 알림이 성공해야 상태 저장 (실패하면 1분 뒤 다시 시도)
  > if [ "$NOW" != "$PREV" ]; then
  >   if [ "$NOW" = BAD ]; then /usr/local/sbin/slack-notify.sh fail MariaDB복제 "$MSG"
  >   else /usr/local/sbin/slack-notify.sh ok MariaDB복제 "$MSG"; fi && echo "$NOW" > $STATE
  > fi
  > EOF
# 실행 권한 + 문법 검사 + 한 번 실행
[root@dbserver1backup ~]# chmod 700 /usr/local/bin/repl_check.sh
[root@dbserver1backup ~]# bash -n /usr/local/bin/repl_check.sh && echo 문법OK
[root@dbserver1backup ~]# /usr/local/bin/repl_check.sh
```

> 2026-11-13 21:09:07 OK IO=Yes SQL=Yes 지연=0초
> 상태가 바뀌었을 때만 알림, 알림이 성공해야 상태를 저장한다 (실패하면 1분 뒤 다시 시도)

### systemd 타이머로 1분마다 실행 (34-4)

```bash
# [106 에서] 서비스 파일
[root@dbserver1backup ~]# cat > /etc/systemd/system/repl-check.service <<'EOF'
  > [Unit]
  > Description=MariaDB replication check (Slack on change)
  > After=mariadb.service
  > [Service]
  > Type=oneshot
  > ExecStart=/usr/local/bin/repl_check.sh
  > EOF
# [106 에서] 타이머 파일 (OnCalendar=minutely : 매분 0초에 실행)
[root@dbserver1backup ~]# cat > /etc/systemd/system/repl-check.timer <<'EOF'
  > [Unit]
  > Description=MariaDB replication check every minute
  > [Timer]
  > OnCalendar=minutely
  > [Install]
  > WantedBy=timers.target
  > EOF
# 켜고 다음 실행 시각을 본다
[root@dbserver1backup ~]# systemctl daemon-reload
[root@dbserver1backup ~]# systemctl enable --now repl-check.timer
[root@dbserver1backup ~]# systemctl list-timers repl-check.timer --no-pager
```

> NEXT 21:10:00 → 1분마다 실행

### 시험 + 결과 (34-5)

```bash
# [106 에서] DB1 은 건드리지 않고 106 에서 복제 받기만 잠깐 멈춘다 (서비스 영향 없음)
[root@dbserver1backup ~]# mariadb -e "STOP SLAVE IO_THREAD;"
```

> 21:14:38 🚨 [dbserver1backup] MariaDB복제 실패 / IO=No SQL=Yes 지연=NULL초

```bash
# [106 에서] 다시 받는다
[root@dbserver1backup ~]# mariadb -e "START SLAVE IO_THREAD;"
```

> 21:16:38 ✅ [dbserver1backup] MariaDB복제 성공 / IO=Yes SQL=Yes 지연=0초

```bash
# 확인한다
[root@dbserver1backup ~]# journalctl -u repl-check -n 5 --no-pager -o cat
```

> OK → BAD → OK 기록

```bash
[root@dbserver1backup ~]# mariadb -e "SHOW SLAVE STATUS\G" | grep -E 'Slave_IO_Running|Slave_SQL_Running|Seconds_Behind_Master'
```

> Yes / Yes / 0
> 결과 : 장애 → 1분 안에 🚨, 복구 → 1분 안에 ✅, 중복 알림 없음
> 주의 : 자동 전환 뒤에는 Backend 알림의 「DB1 ok」 만으로 DB1 상태를 판단하지 않는다 → DB1 장애는 106 복제 알림(🚨 MariaDB복제 실패)으로 확인

```bash
# 되돌리기 (알림만 끄기) — 필요할 때만
[root@dbserver1backup ~]# systemctl disable --now repl-check.timer
```

