# 03 · 물리 백업 · 자동화 · Slack 알림

팀 워크북의 DB1 · MariaDB 파트에서 옮긴 작업 기록입니다. `#` 줄은 바로 아래 명령이 하는 일, 인용 줄은 성공 기준과 이유입니다. IP는 실제 값이 아니고 비밀번호는 `<자리표시>`입니다. PDF에서 옮겨서 줄바꿈이 어색한 곳이 있습니다.

## 물리 백업 실습 (전체 · 증분 · 차등 + 장애 복구)

- 6장 · 12쪽의 논리 백업(mariadb-dump)은 테이블 단위 복구용입니다.
- DB 전체를 되살리는 용도로 물리 백업(mariadb-backup)을 더합니다.

### 준비 확인

```bash
# mariadb-backup 은 서버와 판이 같아야 한다
[root@dbserver1 ~]# rpm -q mariadb-server mariadb-backup
  > 둘 다 10.11.18
[root@dbserver1 ~]# mariadb -e "SELECT @@datadir;"
  > /var/lib/mysql/
[root@dbserver1 ~]# df -h /BACKUP
  > 9.8G 중 9.3G 남음
[root@dbserver1 ~]# du -sh /var/lib/mysql
  > 359M
```

> 실습(전체 · 증분 2 · 차등 · 복구용)에 공간이 충분하다

### 전체 → 증분 2번 → 차등 + 크기 비교

```bash
# 시험 테이블 : 백업 단계마다 한 줄씩 넣어서 「무엇이 백업에 들어갔는지」 확인
[root@dbserver1 ~]# mariadb tourdb -e "CREATE TABLE backup_test (id INT AUTO_INCREMENT PRIMARY KEY, step VARCHAR(20), created_at DATETIME DEFAULT NOW());INSERT INTO backup_test(step) VALUES('full');"
[root@dbserver1 ~]# mkdir -p /BACKUP/xb_test && chmod 700 /BACKUP/xb_test

[root@dbserver1 ~]# cd /BACKUP/xb_test
# 전체 백업 (서비스 중단 없이)
[root@dbserver1 xb_test]# mariadb-backup --backup --target-dir=full
# 증분1 : 기준 = 전체
[root@dbserver1 xb_test]# mariadb tourdb -e "INSERT INTO backup_test(step) VALUES('inc1');"
[root@dbserver1 xb_test]# mariadb-backup --backup --target-dir=inc1 --incremental-basedir=full
# 증분2 : 기준 = 증분1 (직전 백업)
[root@dbserver1 xb_test]# mariadb tourdb -e "INSERT INTO backup_test(step) VALUES('inc2');"
[root@dbserver1 xb_test]# mariadb-backup --backup --target-dir=inc2 --incremental-basedir=inc1
# 차등 : 기준 = 전체 → inc1 · inc2 변경이 모두 들어간다
[root@dbserver1 xb_test]# mariadb-backup --backup --target-dir=diff --incremental-basedir=full
# 백업 뒤에 넣은 줄 → 복구하면 사라져야 정상 (마지막 백업 이후 변경은 잃음 = RPO)
[root@dbserver1 xb_test]# mariadb tourdb -e "INSERT INTO backup_test(step) VALUES('after');"
# 크기를 비교한다
[root@dbserver1 xb_test]# du -sh full inc1 inc2 diff
  > full 261M / inc1 24M / inc2 24M / diff 24M
```

> 고른 방식 : 전체 + 증분 (증분은 전체의 약 3~9%, 공간 약 90% 절약. DB 가 작아 복구 단계가 많아 도 1~2분)

### 장애 재현 + 복구 (전체 + 증분1 + 증분2)

```bash
# prepare 는 파일을 바꾸므로 복사본으로 진행 (원본 full 보호)
[root@dbserver1 xb_test]# cp -a full restore
[root@dbserver1 xb_test]# mariadb-backup --prepare --target-dir=restore
[root@dbserver1 xb_test]# mariadb-backup --prepare --target-dir=restore --incremental-dir=inc1
[root@dbserver1 xb_test]# mariadb-backup --prepare --target-dir=restore --incremental-dir=inc2
# 장애 재현 : 서비스 중지 + 데이터 폴더 치우기 (지우지 않고 이름만 바꿔 보관)
[root@dbserver1 xb_test]# systemctl stop mariadb
[root@dbserver1 xb_test]# mv /var/lib/mysql /var/lib/mysql_old_$(date +%H%M)
# 복구한다
[root@dbserver1 xb_test]# mariadb-backup --copy-back --target-dir=restore
[root@dbserver1 xb_test]# chown -R mysql:mysql /var/lib/mysql
```

> 복사한 파일 주인을 mysql 로

```bash
[root@dbserver1 xb_test]# restorecon -R /var/lib/mysql
```

> Rocky 는 SELinux 라벨 복원 필수

```bash
[root@dbserver1 xb_test]# systemctl start mariadb
# 확인한다
[root@dbserver1 xb_test]# mariadb -t tourdb -e "SELECT * FROM backup_test;"
```

> full · inc1 · inc2 3줄만 있고 after 가 없으면 성공 (증분이 순서대로 합쳐짐)

```bash
[root@dbserver1 xb_test]# mariadb -t tourdb -e "SELECT COUNT(*) FROM places;"
```

> 860. capacity 칸 · 계정 권한도 복구됨
> 걸린 시간 약 1~2분. 복구 직후 업그레이드 경고 → mariadb-upgrade 실행 → already upgraded (문제 없음)

### 트러블슈팅 : 복구 후 웹 검색 실패

```bash
# 증상 : DB 는 정상인데 프론트 검색이 실패
# 원인 : 방화벽에서 Backend(101) → DB1(3306) 허용 규칙이 빠져 있었다
[root@dbserver1 ~]# firewall-cmd --list-rich-rules
```

> 3306 규칙이 없었다

```bash
# 해결 : 규칙 다시 넣기 (--permanent : 재부팅 후에도 유지)
[root@dbserver1 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.101" port port="3306" protocol="tcp" accept'
[root@dbserver1 ~]# firewall-cmd --reload
[root@dbserver1 ~]# firewall-cmd --list-rich-rules
```

> 10.10.56.101 · 3306 한 줄 → 웹 검색 정상
> 교훈 : 「DB 가 켜졌다」로 끝내지 않고 건수 → 권한 → 방화벽 → 웹 화면까지 확인해야 복구 완료

## 백업 자동화 + 백업 서버(106) 원격 보관

### 물리 백업 스크립트 (/usr/local/bin/backup_xb.sh)

- 처음 만든 판입니다.
- 31장 2) · 40쪽에서 실패 때 1 로 끝나게 고칩니다.

```bash
# 사용법 : backup_xb.sh full | inc     (inc 는 직전 백업을 기준으로 증분)
[root@dbserver1 ~]# cat > /usr/local/bin/backup_xb.sh << 'EOF'
#!/bin/bash
set -o pipefail; umask 077
BASE=/BACKUP/xb; LOG=$BASE/xb.log; NOW=$(date +%F_%H%M); mkdir -p $BASE
if [ "$1" = full ]; then T=$BASE/full_$NOW; OPT=""
else LAST=$(ls -dt $BASE/full_* $BASE/inc_* 2>/dev/null | head -1)   # 직전 백업이 기준
     [ -z "$LAST" ] && { echo "$(date '+%F %T') FAIL 전체 백업 없음" >> $LOG; exit 1; }
     T=$BASE/inc_$NOW; OPT="--incremental-basedir=$LAST"; fi
if mariadb-backup --backup --target-dir=$T $OPT >> $BASE/xb_detail.log 2>&1
then echo "$(date '+%F %T') OK   $1 $T" >> $LOG
else echo "$(date '+%F %T') FAIL $1 $T" >> $LOG; rm -rf $T; fi
# 14일 지난 백업 자동 삭제
find $BASE -maxdepth 1 -type d \( -name 'full_*' -o -name 'inc_*' \) -mtime +14 -exec rm -rf{} +EOF
[root@dbserver1 ~]# chmod 700 /usr/local/bin/backup_xb.sh
# 직접 실행해 본다 (전체 → 1분 뒤 증분)
[root@dbserver1 ~]# /usr/local/bin/backup_xb.sh full; sleep 60; /usr/local/bin/backup_xb.shinc
[root@dbserver1 ~]# cat /BACKUP/xb/xb.log
  > OK full / OK inc
[root@dbserver1 ~]# du -sh /BACKUP/xb/*_*
  > full 252M / inc 6.7M
```

### 백업 서버(106) 준비 + 복사 스크립트

```bash
# [106 에서] 받을 폴더 (root 만 접근)
[root@dbserver1backup ~]# mkdir -p /BACKUP_REMOTE/db1 && chmod 700 /BACKUP_REMOTE/db1
# [DB1 에서] 백업 전용 SSH 키 → 106 에 등록 → 비밀번호 없이 접속 확인
```

> 키는 보내는 쪽(DB1)에서 만들어야 한다 (프롬프트 [root@dbserver1 ~] 확인)

```bash
[root@dbserver1 ~]# ssh-keygen -t ed25519 -N "" -f /root/.ssh/id_backup
[root@dbserver1 ~]# ssh-copy-id -i /root/.ssh/id_backup.pub root@10.10.56.106
```

> 106 의 root 비밀번호는 직접 입력한다 (한 번만)

```bash
[root@dbserver1 ~]# ssh -i /root/.ssh/id_backup -o BatchMode=yes root@10.10.56.106 hostname
  > dbserver1backup.cloud.com
[root@dbserver1 ~]# rpm -q rsync
  > DB1 3.4.1 / 106 3.5.0
# [DB1 에서] 복사 스크립트
```

> --delete : DB1 에서 보관 기간이 지나 지운 백업은 106 에서도 지운다 (두 곳을 똑같이 맞춤)

```bash
[root@dbserver1 ~]# cat > /usr/local/bin/backup_offsite.sh << 'EOF'
#!/bin/bash
set -o pipefail
LOG=/BACKUP/offsite.log
DEST=root@10.10.56.106:/BACKUP_REMOTE/db1/
if rsync -a --delete -e "ssh -i /root/.ssh/id_backup -o BatchMode=yes" \
     /BACKUP/mariadb /BACKUP/xb "$DEST" >> /BACKUP/offsite_detail.log 2>&1
then echo "$(date '+%F %T') OK   -> $DEST" >> $LOG
else echo "$(date '+%F %T') FAIL -> $DEST" >> $LOG; exit 1; fi
EOF
[root@dbserver1 ~]# chmod 700 /usr/local/bin/backup_offsite.sh
```

### systemd 타이머로 자동 실행 (cron 대체)

- cron 대신 systemd 타이머를 쓴 이유 : Persistent=true 로 PC 가 꺼져서 못 돌린 백업을 다음에 켜 질 때 바로 실행합니다(밤에 꺼지는 강의실 PC).
- systemctl list-timers 로 다음 실행 시각, journalctl 로 실행 기록을 봅니다.
- 6장 · 12쪽의 cron(30 12 * * *)은 이 단계에서 지웁니다.

```bash
# mk 이름 설명 실행명령 실행시각 → .service(무엇을) + .timer(언제) 두 파일 생성
[root@dbserver1 ~]# mk() {
cat > /etc/systemd/system/$1.service << EOF
[Unit]
Description=$2
After=mariadb.service
[Service]
Type=oneshot
ExecStart=$3
EOF
cat > /etc/systemd/system/$1.timer << EOF
[Unit]
Description=$2 timer
[Timer]
OnCalendar=$4
Persistent=true
[Install]
WantedBy=timers.target
EOF
}
# 타이머 4개를 만든다
[root@dbserver1 ~]# mk backup-tourdb    "MariaDB logical backup"      "/usr/local/bin/backup_tourdb.sh"   "*-*-* 12:30:00"
[root@dbserver1 ~]# mk backup-xb-full   "MariaDB physical full backup" "/usr/local/bin/backup_xb.sh full" "Mon 12:00"
[root@dbserver1 ~]# mk backup-xb-inc    "MariaDB physical incremental" "/usr/local/bin/backup_xb.sh inc" "Tue..Fri 12:00"
[root@dbserver1 ~]# mk backup-offsite   "Copy backups to backupserver" "/usr/local/bin/backup_offsite.sh" "Mon..Fri 13:00"
# 같은 백업이 두 번 돌지 않게 기존 cron 삭제 → 타이머 켜기
[root@dbserver1 ~]# rm -f /etc/cron.d/backup_tourdb /etc/cron.d/backup_xb
[root@dbserver1 ~]# systemctl daemon-reload
[root@dbserver1 ~]# systemctl enable --now backup-tourdb.timer backup-xb-full.timer backup-xb-inc.timer backup-offsite.timer
# 실행할 명령 경로 확인

[root@dbserver1 ~]# grep ExecStart /etc/systemd/system/backup-*.service
```

> 4줄이 나오면 성공

### 확인 + 실습 폴더 정리

```bash
# 타이머 4줄 + NEXT(다음 실행 시각)
[root@dbserver1 ~]# systemctl list-timers 'backup-*' --no-pager
# 복사 한 번 직접 실행 → OK 기록 + 106 에 파일 확인
[root@dbserver1 ~]# systemctl start backup-offsite.service
[root@dbserver1 ~]# cat /BACKUP/offsite.log
  > OK -> root@10.10.56.106:/BACKUP_REMOTE/db1/
[root@dbserver1 ~]# ssh -i /root/.ssh/id_backup root@10.10.56.106 "hostname; du -sh /BACKUP_REMOTE/db1/*"
  > mariadb 36M (논리) / xb 259M (물리 전체 252M + 증분 6.7M)
```

> 최종 구성 : 원본 DB 디스크 → 백업 디스크(/BACKUP, /dev/sda4) → 백업 서버(106) 3곳 보관
> 월 12:00 물리 전체 / 화~금 12:00 증분 / 매일 12:30 논리 / 평일 13:00 106 복사
> 개선 방향 : 바이너리 로그로 원하는 시점 복구(PITR), 다른 PC · 클라우드로 복사, 실패 시 알림(→ 3 1장 · 40쪽)

```bash
# 실습 폴더 삭제 (backup_test 테이블은 시연용으로 남김)
[root@dbserver1 ~]# rm -rf /BACKUP/xb_test
```

## 백업 결과 Slack 알림 (systemd OnSuccess / OnFailure)

- 같은 작업 순서가 파트 9 알림 14-6 · 201쪽 에 있습니다.
- 백업이 실패해도 xb.log 에만 남아 아무도 모르는 문제를 막습니다.
- 백업 서비스 파일은 그대로 두고 「백업 서비스가 끝나면 알림 서비스 실행」만 연결합니다(DB2 · Backend 와 같은 방법, 알림 채널 #tour-alert).

### 배경 + 사전 확인

```bash
# 알림을 붙일 서비스 확인
[root@dbserver1 ~]# U=backup-xb-inc
[root@dbserver1 ~]# systemctl cat "$U.service"
```

> Type=oneshot / Restart= 없음 → StartLimit 설정 불필요

```bash
[root@dbserver1 ~]# systemctl list-timers 'backup-*' --no-pager
```

> 타이머 4개 확인

```bash
# DB1 이 인터넷(Slack)에 나갈 수 있는지
[root@dbserver1 ~]# curl -sS -m 5 -o /dev/null -w '%{http_code}\n' https://hooks.slack.com
  > 302
```

> 302 면 연결됨 (000 이면 안 됨)

```bash
[root@dbserver1 ~]# ip route | grep default
  > default via 10.0.2.2 dev enp0s3
```

> NAT 어댑터로 인터넷

### 트러블슈팅 : 실패해도 성공(0)으로 끝나는 스크립트 수정

- 30장 1) · 38쪽의 backup_xb.sh 는 mariadb-backup 이 실패해도 FAIL 기록 → 폴더 삭제 → 마지막 find 성공 → 종료 코드 0 이 되어, systemd 가 「성공」으로 보고 실패했는데 ✅ 알림이 갑니다.
- 실패하면 RC=1 을 기억해 두고 마지막에 exit $RC 로 끝내게 고칩니다.
- 결과 줄은 tee -a 로 로그 파일과 화면(journal)에 같이 내보내 알림의 「마지막 로그」에 크기가 붙게 합니다.

```bash
# 백업이 도는 중에 덮어쓰지 않기 : inactive 일 때 수정
[root@dbserver1 ~]# systemctl is-active backup-xb-inc.service
[root@dbserver1 ~]# cat > /usr/local/bin/backup_xb.sh << 'EOF'
#!/bin/bash
# 물리 백업: backup_xb.sh full | inc
set -o pipefail; umask 077

BASE=/BACKUP/xb; LOG=$BASE/xb.log; NOW=$(date +%F_%H%M); mkdir -p $BASE
RC=0                                                    # 결과 코드 0=성공 1=실패 (추가)if [ "$1" = full ]; then T=$BASE/full_$NOW; OPT=""else LAST=$(ls -dt $BASE/full_* $BASE/inc_* 2>/dev/null | head -1)   # 직전 백업이 기준
     [ -z "$LAST" ] && { echo "$(date '+%F %T') FAIL 전체 백업 없음" | tee -a $LOG; exit 1; }
     T=$BASE/inc_$NOW; OPT="--incremental-basedir=$LAST"; fi
# tee -a : 로그 파일에 쓰면서 화면(journal)에도 출력 → Slack 알림에 이 줄이 붙음
if mariadb-backup --backup --target-dir=$T $OPT >> $BASE/xb_detail.log 2>&1
then echo "$(date '+%F %T') OK   $1 $T ($(du -sh $T | cut -f1))" | tee -a $LOGelse echo "$(date '+%F %T') FAIL $1 $T" | tee -a $LOG; rm -rf $T; RC=1; fi
# 14일 지난 백업 자동 삭제
find $BASE -maxdepth 1 -type d \( -name 'full_*' -o -name 'inc_*' \) -mtime +14 -exec rm -rf{} +exit $RC                                                # 실패면 1로 끝남 (추가)EOF
[root@dbserver1 ~]# chmod 700 /usr/local/bin/backup_xb.sh
[root@dbserver1 ~]# bash -n /usr/local/bin/backup_xb.sh
```

> 출력이 없으면 문법 정상

```bash
# 고친 줄 확인
[root@dbserver1 ~]# grep -n -E 'RC=|exit \$RC|tee' /usr/local/bin/backup_xb.sh
```

> RC=0 / tee -a 3개 / RC=1 / exit $RC → 6줄
> 백업 방법(전체 · 증분, 보관 14일, 저장 위치)은 그대로. 결과를 보고하는 방법만 바뀐다

### Webhook URL 저장 + 알림 스크립트 복사

- Webhook URL 은 Slack 채널에 글을 쓸 수 있는 비밀 주소라 문서 · 캡처 · 발표 자료 · 이 워크북에 남기지 않습니다.
- 저장 명령은 파트 9 의 14-1 ② 와 같습니다.

```bash
# Webhook URL 을 권한 600 파일로 저장한다 (이 줄만 따로 붙여 넣고, 물음이 나오면 URL 을 붙여 넣는
```

다. 화면에는 안 보임)

```bash
[root@dbserver1 ~]# ( umask 077; read -rsp 'Slack Webhook URL 붙여넣기: ' SLACK_URL; echo; printf '%s\n' "$SLACK_URL" > /root/.slack_webhook )
# 저장 확인
[root@dbserver1 ~]# ls -l /root/.slack_webhook
[root@dbserver1 ~]# grep -c '^https://hooks.slack.com/services/' /root/.slack_webhook
```

> -rw------- root 이고 1 이면 형식 정상

```bash
# 알림 스크립트 : DB2 에 이미 설치된 것을 그대로 복사
[root@dbserver1 ~]# scp root@10.10.56.103:/usr/local/sbin/slack-notify.sh /usr/local/sbin/slack-notify.sh
```

> DB2 root 비밀번호는 직접 입력한다

```bash
[root@dbserver1 ~]# chmod 700 /usr/local/sbin/slack-notify.sh
[root@dbserver1 ~]# bash -n /usr/local/sbin/slack-notify.sh
[root@dbserver1 ~]# md5sum /usr/local/sbin/slack-notify.sh
  > 17e5880ff32d3fd74f97501575c34902
```

> DB2 · Backend 와 같은 파일

```bash
# 시험 메시지
[root@dbserver1 ~]# /usr/local/sbin/slack-notify.sh test 연결확인
```

> 「Slack 응답: 200」 + 채널에 🔔 [dbserver1] 연결확인 시험 메시지

### 알림 서비스 2개 + 백업 서비스에 연결

```bash
[root@dbserver1 ~]# U=backup-xb-inc
# 성공 알림 서비스 (템플릿 : %i 자리에 백업 서비스 이름이 들어감)
[root@dbserver1 ~]# cat > /etc/systemd/system/slack-notify-ok@.service <<'EOF'[Unit]

Description=Slack 알림 (성공): %i
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/slack-notify.sh ok %i
EOF
# 실패 알림 서비스
[root@dbserver1 ~]# cat > /etc/systemd/system/slack-notify-fail@.service <<'EOF'[Unit]Description=Slack 알림 (실패): %i[Service]Type=oneshotExecStart=/usr/local/sbin/slack-notify.sh fail %iEOF
# 증분 백업 서비스에 연결 (원래 서비스 파일은 그대로, 덧붙임 설정 파일 .d/slack.conf 만 추가)
```

> %N : 이 설정이 붙은 서비스 이름으로 자동으로 바뀐다

```bash
[root@dbserver1 ~]# mkdir -p "/etc/systemd/system/$U.service.d"
[root@dbserver1 ~]# cat > "/etc/systemd/system/$U.service.d/slack.conf" <<'EOF'[Unit]OnSuccess=slack-notify-ok@%N.serviceOnFailure=slack-notify-fail@%N.serviceEOF
[root@dbserver1 ~]# systemctl daemon-reload
[root@dbserver1 ~]# systemctl show -p OnSuccess,OnFailure "$U.service"
  > OnSuccess=slack-notify-ok@backup-xb-inc.service
  > OnFailure=slack-notify-fail@backup-xb-inc.service
```

> [트러블슈팅] 이 단계를 건너뛰고 시험부터 하면 Unit slack-notify-fail@backup-xb-inc.service n ot found (알림 서비스 파일이 아직 없어서) → 4) 를 먼저 실행

### 시험 + 결과

```bash
# ① 실패 알림 모양 미리 보기 (백업은 안 돌아감)
[root@dbserver1 ~]# systemctl start "slack-notify-fail@$U.service"
# ② 실제 증분 백업 1회 → 끝나면 ✅ 알림 (프롬프트가 돌아올 때까지 기다리기)
[root@dbserver1 ~]# systemctl start "$U.service"
[root@dbserver1 ~]# systemctl show -p Result --value "$U.service"
  > success
[root@dbserver1 ~]# tail -1 /BACKUP/xb/xb.log
  > OK inc /BACKUP/xb/inc_2026-11-12_1210 (6.7M)
[root@dbserver1 ~]# journalctl -u "slack-notify-ok@$U.service" -n 3 --no-pager
  > Slack 응답: 200
```

> 결과 (2026-11-12) : 🔔 12:06 연결확인 → 🚨 실패 미리 보기 → ✅ 12:10 실제 증분 백업, 3개 모 두 #tour-alert 에 도착
> ✅ 알림에 시작 · 종료 시각 + 마지막 로그(OK inc … 6.7M)가 붙음 = 고친 스크립트로 실행됨

### 전체 백업에도 연결 (작업서 범위 밖, 추가)

- 증분은 전체 백업을 기준으로 쌓이므로, 전체가 실패하면 그 주 증분은 복구에 못 씁니다.
- 실패를 바로 알아야 하는 쪽은 오히려 전체 백업(월 12:00)입니다.

```bash
# 같은 slack.conf 를 복사만 하면 된다 (%N 이 backup-xb-full 로 자동 변경)
[root@dbserver1 ~]# mkdir -p /etc/systemd/system/backup-xb-full.service.d
[root@dbserver1 ~]# cp /etc/systemd/system/backup-xb-inc.service.d/slack.conf /etc/systemd/system/backup-xb-full.service.d/
[root@dbserver1 ~]# systemctl daemon-reload
[root@dbserver1 ~]# systemctl show -p OnSuccess,OnFailure backup-xb-full.service
  > slack-notify-ok@backup-xb-full.service / slack-notify-fail@backup-xb-full.service
```

> 시험으로 전체 백업은 돌리지 않는다 (250MB 추가 + 이후 증분 기준이 바뀜) → 11/16(월) 12:00 알림 으로 확인

```bash
# 되돌리기 (알림만 끄기, 백업은 그대로 돎) — 필요할 때만
[root@dbserver1 ~]# rm -f /etc/systemd/system/backup-xb-inc.service.d/slack.conf && systemctl daemon-reload
```

