# 04 · Master → Slave 복제

팀 워크북의 DB1 · MariaDB 파트에서 옮긴 작업 기록입니다. `#` 줄은 바로 아래 명령이 하는 일, 인용 줄은 성공 기준과 이유입니다. IP는 실제 값이 아니고 비밀번호는 `<자리표시>`입니다. PDF에서 옮겨서 줄바꿈이 어색한 곳이 있습니다.

## Master → Slave 복제 (DB1 → 106 스탠바이)

- 초기 데이터를 옮기는 방법은 두 가지입니다 — 물리 백업(mariadb-backup) 복구, 또는 mariadb-dump - -all-databases 가져오기.
- 이 워크북은 물리 백업 복구 방식입니다(아래 3)의 GTID 0-1-2 와 의 gtid_slave_pos 가 이어짐).

```text
구분      내용
구성      DB1 10.10.56.102 = Master / 백업 서버 10.10.56.106 = Slave (스탠바이, 읽기 전용)
원리      DB1 이 바뀐 내용을 바이너리 로그(binlog)에 기록 → 106 이 그 로그를 읽어 와서 똑같이 실행
백업과     백업 = 되돌리기(실수로 지운 것 복구) / 스탠바이 = 대신하기(서버 장애 때 바로 넘어감). 실수로 지운
차이      것은 106 에서도 같이 지워지므로 29~31장 · 36~43쪽 백업은 그대로 둔다
```

장애 때 Slave 를 Master 로 승격하지 않는다. Backend 가 읽기만 Slave 로 돌린다 (33장 · 45쪽 · Backend 1
7장 · 173쪽)

### 구성 + 106 준비

```bash
# [106 에서] 사전 확인
[root@dbserver1backup ~]# rpm -q mariadb-server mariadb-backup
  > not installed
[root@dbserver1backup ~]# ping -c 2 -W 2 8.8.8.8
```

> 0% packet loss → NAT(enp0s3)로 인터넷 됨

```bash
[root@dbserver1backup ~]# df -h / /BACKUP_REMOTE; free -h
  > 남은 디스크 48G / 메모리 2.3G
# [106 에서] MariaDB 설치 (Master 와 같은 판이어야 복제 · 복구가 안전)
[root@dbserver1backup ~]# dnf install -y mariadb-server mariadb-backup
[root@dbserver1backup ~]# rpm -q mariadb-server mariadb-backup
  > 둘 다 10.11.18-1.el10_2
```

> 아직 켜지 않는다. 데이터는 3) 에서 DB1 백업으로 채운다

### DB1 Master 설정 (바이너리 로그 + 복제 계정 + 방화벽)

```bash
# [DB1 에서] 지금 상태
[root@dbserver1 ~]# mariadb -e "SHOW VARIABLES WHERE Variable_name IN ('log_bin','server_id','gtid_domain_id');"
  > log_bin OFF / server_id 1 / gtid_domain_id 0
# 복제 설정 파일 (따로 두기 → 되돌릴 때 이 파일만 지우면 됨)
[root@dbserver1 ~]# cat > /etc/my.cnf.d/99-replication.cnf << 'EOF'
[mysqld]
# 서버 번호 : 마스터 1 / 세컨더리 2 (서로 달라야 함)
server_id = 1
# 바이너리 로그 : 바뀐 내용을 기록하는 "일기" (데이터 폴더 안 mariadb-bin.000001 …)
log_bin = mariadb-bin
# ROW : 바뀐 행 자체를 기록 → 세컨더리에서 가장 정확하게 재현
binlog_format = ROW
# 7일 지난 바이너리 로그 자동 삭제
binlog_expire_logs_seconds = 604800
EOF
# 적용 (몇 초 동안 접속 끊김 → 단체방에 미리 알림)
[root@dbserver1 ~]# systemctl restart mariadb
[root@dbserver1 ~]# mariadb -e "SHOW VARIABLES LIKE 'log_bin'; SHOW MASTER STATUS;"

  > log_bin ON / mariadb-bin.000001 · Position 330
# 복제 전용 계정 : 106 에서만 접속 / REPLICATION SLAVE = 바이너리 로그 읽기만 (데이터 조회 · 수정
```

불가)

```bash
[root@dbserver1 ~]# mariadb -e "CREATE USER 'repl'@'10.10.56.106' IDENTIFIED BY '<REPL_PASSWORD>';GRANT REPLICATION SLAVE ON *.* TO 'repl'@'10.10.56.106';"
```

> <REPL_PASSWORD> 자리에 직접 정한 비밀번호를 넣는다 (팀 규칙대로)

```bash
[root@dbserver1 ~]# mariadb -e "SHOW GRANTS FOR 'repl'@'10.10.56.106';"
# 방화벽 : 3306 을 101(백엔드)에 이어 106 에도 허용
[root@dbserver1 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.106" port port="3306" protocol="tcp" accept'
[root@dbserver1 ~]# firewall-cmd --reload
[root@dbserver1 ~]# firewall-cmd --list-rich-rules
```

> 101 · 106 두 줄. 재시작 뒤 웹 검색까지 확인 (29장 4) · 37쪽 교훈)

### 초기 데이터 옮기기 (DB1 전체 백업 → 106)

- Slave 는 Master 와 「똑같은 상태」에서 시작해야 그 뒤 변경을 따라갈 수 있습니다.
- 물리 전체 백업을 106 에 복구합니다(29장 3) · 37쪽 복구 절차와 같음).

```bash
# [DB1 에서] 복제 시작용 전체 백업 (서비스 중단 없음, 정기 백업 폴더 xb 와 따로)
[root@dbserver1 ~]# mariadb-backup --backup --target-dir=/BACKUP/repl_init
[root@dbserver1 ~]# mariadb-backup --prepare --target-dir=/BACKUP/repl_init
```

> completed OK! 가 나오면 성공

```bash
# 이 백업이 바이너리 로그의 어디까지인지 → 106 이 여기부터 이어 받는다
[root@dbserver1 ~]# cat /BACKUP/repl_init/xtrabackup_binlog_info
  > mariadb-bin.000001 673 0-1-2
```

> 0-1-2 = GTID (도메인 0 - 서버 1번 - 2번째 변경) = repl 계정 만든 2건까지 백업에 포함
> prepare 중 「Last binlog file , position 0」 은 에러 아님 (위치는 위 파일에 있음)

```bash
# 문자셋 설정과 백업을 106 으로 복사 (SSH 키 사용)
[root@dbserver1 ~]# scp -i /root/.ssh/id_backup /etc/my.cnf.d/99-utf8mb4.cnf root@10.10.56.106:/etc/my.cnf.d/
[root@dbserver1 ~]# rsync -a -e "ssh -i /root/.ssh/id_backup" /BACKUP/repl_init/ root@10.10.56.106:/root/repl_init/
# [106 에서] 데이터 폴더가 비어 있는지 확인 후 복구
[root@dbserver1backup ~]# ls -A /var/lib/mysql
```

> 아무것도 안 나와야 한다

```bash
[root@dbserver1backup ~]# mariadb-backup --copy-back --target-dir=/root/repl_init
[root@dbserver1backup ~]# chown -R mysql:mysql /var/lib/mysql
[root@dbserver1backup ~]# restorecon -R /var/lib/mysql
```

> SELinux 라벨 복원

```bash
# [106 에서] Slave 설정 파일
[root@dbserver1backup ~]# cat > /etc/my.cnf.d/99-replication.cnf << 'EOF'
[mysqld]
# 서버 번호 2
server_id = 2
# 읽기 전용 : 일반 계정의 직접 쓰기를 막음 (복제로 들어오는 변경은 허용)
read_only = ON
# 릴레이 로그 : DB1 에서 받아 온 로그를 잠깐 저장하는 파일
relay_log = relay-bin
EOF
[root@dbserver1backup ~]# systemctl enable --now mariadb
[root@dbserver1backup ~]# mariadb -e "SELECT COUNT(*) FROM tourdb.places; SHOW VARIABLES WHERE Variable_name IN ('server_id','read_only');"
  > places 860 / read_only ON / server_id 2
```

> 물리 백업으로 옮겼으므로 tour_reader@10.10.56.101 계정도 같이 넘어온다

### 복제 시작

```bash
# [106 에서] 백업 시점(0-1-2) 다음 변경부터 DB1 에서 이어 받기
[root@dbserver1backup ~]# mariadb -e "
SET GLOBAL gtid_slave_pos = '0-1-2';
CHANGE MASTER TO
  MASTER_HOST='10.10.56.102', MASTER_PORT=3306,
  MASTER_USER='repl', MASTER_PASSWORD='<REPL_PASSWORD>',
  MASTER_USE_GTID=slave_pos;
START SLAVE;"
```

> <REPL_PASSWORD> 자리에 2) 에서 정한 복제 계정 비밀번호를 넣는다

```bash
# 상태 확인
[root@dbserver1backup ~]# mariadb -e "SHOW SLAVE STATUS\G" | grep -E 'Slave_IO_Running|Slave_SQL_Running|Seconds_Behind_Master|Last_IO_Error|Last_SQL_Error|Gtid_IO_Pos'
  > Slave_IO_Running Yes      (DB1 에서 로그를 받아 오는 중)
  > Slave_SQL_Running Yes     (받은 로그를 실행하는 중)
  > Seconds_Behind_Master 0   (지연 없음)
  > Last_IO_Error / Last_SQL_Error 빈칸 / Gtid_IO_Pos 0-1-2
```

> waiting for more updates (새 변경을 기다리는 중)
> MASTER_CONNECT_RETRY = 10 을 더하면 Master 가 죽었다 살아날 때 10초마다 다시 붙는다 (기본 60 초)

### 동작 확인 + 정리

```bash
# [DB1 에서] 시험 줄 입력
[root@dbserver1 ~]# mariadb -t tourdb -e "INSERT INTO backup_test(step) VALUES('repl_test');SELECT * FROM backup_test ORDER BY id DESC LIMIT 2;"
[root@dbserver1 ~]# mariadb -e "SELECT @@gtid_binlog_pos;"
  > id 4 repl_test 2026-11-12 19:21:29 / gtid_binlog_pos 0-1-3 (변경 1건 늘어남)
# [106 에서] 같은 줄이 보이는지
[root@dbserver1backup ~]# mariadb -t tourdb -e "SELECT * FROM backup_test ORDER BY id DESC LIMIT 2;"
[root@dbserver1backup ~]# mariadb -e "SHOW SLAVE STATUS\G" | grep -E 'Slave_IO_Running|Slave_SQL_Running|Seconds_Behind_Master|Gtid_IO_Pos'
  > id 4 repl_test 19:21:29 가 그대로 보임 / Yes · Yes · 0 / Gtid_IO_Pos 0-1-3
```

> DB1 에 넣은 변경이 106 에 바로 복제됨 (양쪽 0-1-3 일치)

```bash
# 정리 : 복제 시작용 임시 백업 삭제 (각 약 250M)
[root@dbserver1 ~]# rm -rf /BACKUP/repl_init
```

> ls /BACKUP : mariadb · xb 그대로

```bash
[root@dbserver1backup ~]# rm -rf /root/repl_init
```

> ls /BACKUP_REMOTE/db1 : mariadb · xb 그대로
> 주의 : read_only 는 일반 계정만 막고 root 는 106 에서도 쓸 수 있다 → 106 에 직접 INSERT · UPD ATE 하면 DB1 과 달라져 복제가 멈출 수 있다 (하지 않기)
> 106 에서 STOP SLAVE → read_only OFF → 백엔드 접속 주소를 106 으로 바꾸는 「승격」 방식은 쓰지 않는다. 장애 때는 33장 · 45쪽 방식(Backend 자동 전환)을 쓴다
> 되돌리기 : [106] STOP SLAVE; RESET SLAVE ALL; / [DB1] 99-replication.cnf 삭제 후 재시작

