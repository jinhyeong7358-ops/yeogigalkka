# DB1 · MariaDB

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

- 1~34장 · 8~55쪽.
- 기준: Rocky Linux 10.2.

## 0. 이 파트로 만드는 것

- DB1 은 CSV 로 받은 정형 데이터를 MariaDB tourdb 에 저장하는 서버입니다.
- Backend(10.10.56.101) 한 대만 3306 포트로 들어와 읽습니다.
[db1 10.10.56.102]

MariaDB 3306

tourdb (utf8mb4)

tour_reader@10.10.56.101 ★ Backend 가 쓰는 읽기 전용 계정

```text
      tour_admin@localhost       ★ DB1 안에서 작업할 때 쓰는 계정
  firewalld
    3306 ← 10.10.56.101 만 허용
```

> root 대신 계정 둘을 나눠 쓴다. 읽기만 하는 쪽과 고치는 쪽을 가르면 Backend 가 뚫려도 데이터를못 바꾼다.

```text
서버           IP                    NIC
db1          10.10.56.102        enp0s8 (내부망) · enp0s3 (NAT, 인터넷용)
backend      10.10.56.101        —
```

- 호스트 이름 : 실제 이름은 dbserver1 입니다.
- /etc/hosts 의 별명 db1 은 그대로 씁니다.
- DB1 은 Master 이고, 10.10.56.106(dbserver1backup)이 Slave(읽기 전용)로 binlog + GTID 복제를 받습니다(32장 · 43쪽).
- 3306 은 Backend(.101) 와 Slave(.106) 두 곳에 엽니다.
- 백업은 논리(6장 · 12쪽) · 물리(29 · 30장 · 36~40쪽) 두 가지이고, 평일 13:00 에 .106 의/BACKUP_REMOTE/db1 로 복사됩니다.

## 1. MariaDB 설치

### 1) 설치 전 확인

```bash
# 네트워크 인터페이스 확인
[root@dbserver1 ~]# ip a
```

> enp0s8 에 10.10.56.102 가 보이면 내부망 정상. enp0s3 은 NAT(인터넷용)

```bash
# 인터넷 연결 확인 (3번만 보내고 끝)
[root@dbserver1 ~]# ping -c 3 8.8.8.8
```

> 패키지를 내려받으려면 인터넷이 돼야 한다

```bash
# MariaDB 가 이미 깔려 있는지 확인
[root@dbserver1 ~]# rpm -q mariadb-server
```

> not installed 가 나오면 설치가 필요하다

### 2) 패키지 설치

```bash
# MariaDB 서버 설치 (-y : 확인 질문에 자동으로 yes)
[root@dbserver1 ~]# dnf install -y mariadb-server
# 설치 확인
[root@dbserver1 ~]# rpm -q mariadb-server
```

> 버전 번호가 나오면 성공

### 3) 서비스 시작과 자동 시작

```bash
# 지금 바로 실행 + 부팅 때 자동 시작 등록
[root@dbserver1 ~]# systemctl enable --now mariadb
```

> enable = 부팅 때 자동 시작, --now = 지금도 시작

```bash
# 실행 상태 확인
[root@dbserver1 ~]# systemctl status mariadb
```

> active (running) 이 나오면 성공. q 로 빠져나온다

## 2. MariaDB 보안 설정

### 1) 초기 보안 설정 실행

```bash
# 초기 보안 설정 스크립트 실행
[root@dbserver1 ~]# mariadb-secure-installation
```

> Rocky 10 기준 이름. 구버전은 mysql_secure_installation

```bash
  > Enter current password for root      : Enter
```

> 설치 직후라 비밀번호가 없다

```bash
  > Switch to unix_socket authentication : n
```

> 기존 방식 유지. OS root 는 비밀번호 없이 mariadb 에 접속된다. 뒤의 자동 백업이 비밀번호 없이 도는 이유

```bash
  > Change the root password             : Y
```

> 새 비밀번호를 2번 입력. 값은 직접 정한다

```bash
  > Remove anonymous users               : Y
```

> 익명 사용자 삭제

```bash
  > Disallow root login remotely         : Y
```

> root 원격 접속 금지

```bash
  > Remove test database                 : Y
```

> 테스트 DB 삭제

```bash
  > Reload privilege tables              : Y
```

> 바꾼 내용을 바로 적용

```bash
  > Thanks for using MariaDB!
```

> 이 문구가 나오면 끝

## 3. DB 와 계정 생성

### 1) 프로젝트 DB 생성

```bash
# root 계정으로 MariaDB 접속 (-p : 비밀번호를 물어본다)
[root@dbserver1 ~]# mariadb -u root -p
# 프로젝트용 데이터베이스 생성
MariaDB [(none)]> CREATE DATABASE tourdb DEFAULT CHARACTER SET utf8mb4;
```

> utf8mb4 = 한글이 깨지지 않게 하는 문자셋

```bash
# 생성 확인
MariaDB [(none)]> SHOW DATABASES;
```

> 목록에 tourdb 가 보이면 성공

### 2) Backend 전용 읽기 계정

```bash
# Backend(10.10.56.101)에서만 접속할 수 있는 계정 생성
MariaDB [(none)]> CREATE USER 'tour_ro'@'10.10.56.101' IDENTIFIED BY '직접 정한 비밀번호';
```

> 따옴표 안에는 본인이 정한 값을 넣는다. 이 문서에는 값을 적지 않는다

```bash
# tourdb 에 조회(SELECT) 권한만 부여
MariaDB [(none)]> GRANT SELECT ON tourdb.* TO 'tour_ro'@'10.10.56.101';
```

> SELECT 만 주면 읽기 전용이 된다

```bash
# 권한 변경을 바로 적용
MariaDB [(none)]> FLUSH PRIVILEGES;
# Backend 와 맞춘 이름으로 계정 이름 변경
MariaDB [(none)]> RENAME USER 'tour_ro'@'10.10.56.101' TO 'tour_reader'@'10.10.56.101';
```

> 이름만 바뀌고 권한은 그대로 따라간다

```bash
# 계정 확인
MariaDB [(none)]> SELECT user, host FROM mysql.user;
```

> tour_reader | 10.10.56.101 이 보이면 성공

```bash
# MariaDB 빠져나가기
MariaDB [(none)]> EXIT;
```

### 3) 작업용 관리자 계정

```bash
# root 대신 쓸 작업용 계정 생성 (DB1 안에서만 접속)
MariaDB [(none)]> CREATE USER 'tour_admin'@'localhost' IDENTIFIED BY '직접 정한 비밀번호';
```

> 주의 : 따옴표 안 글자가 그대로 비밀번호가 된다. 예시 글자를 그대로 넣었다면 ALTER USER 로 다시바꾼다

```bash
# tourdb 안에서만 모든 권한 부여
MariaDB [(none)]> GRANT ALL PRIVILEGES ON tourdb.* TO 'tour_admin'@'localhost';
```

> 최소 권한 원칙. 다른 DB · 시스템 DB 는 건드릴 수 없다

```bash
# 권한 변경을 바로 적용
MariaDB [(none)]> FLUSH PRIVILEGES;
# 권한 확인
MariaDB [(none)]> SHOW GRANTS FOR 'tour_admin'@'localhost';
# 접속 테스트
[root@dbserver1 ~]# mariadb -u tour_admin -p tourdb -e "SELECT CURRENT_USER(), DATABASE();"
```

> tour_admin@localhost | tourdb 가 나오면 성공

## 4. 방화벽과 접속 설정

### 1) 방화벽 상태 확인

```bash
# firewalld 가 켜져 있는지 확인
[root@dbserver1 ~]# systemctl is-active firewalld
```

> active 가 나와야 한다

### 2) Backend 전용 3306 포트 허용

```bash
# Backend(10.10.56.101)에서 오는 3306 접속만 허용
[root@dbserver1 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.101" port port="3306" protocol="tcp" accept'
```

> --permanent = 재부팅 뒤에도 유지, rich-rule = 출발지 IP 를 지정하는 세부 규칙

```bash
# 방화벽 설정을 다시 불러와 적용
[root@dbserver1 ~]# firewall-cmd --reload
# 적용 확인
[root@dbserver1 ~]# firewall-cmd --list-all
```

> rich rules 에 10.10.56.101 / 3306 규칙이 보이면 성공

> services 에 mysql 이 없어야 한다 (있으면 전체 허용)

### 3) MariaDB 접속 대기 주소 확인

```bash
# MariaDB 가 어느 주소로 접속을 받는지 확인
[root@dbserver1 ~]# ss -tlnp | grep 3306
```

> 0.0.0.0:3306 이면 모든 주소에서 받는다. 거르는 일은 방화벽이 한다

> 127.0.0.1:3306 이면 자기 자신만 받으므로 bind-address 를 고쳐야 한다

### 4) Backend 에서 3306 연결 확인

```bash
# DB1 의 3306 포트가 열려 있는지 TCP 연결만 시도 (Backend 에서 실행)
[root@backend ~]# timeout 3 bash -c '</dev/tcp/10.10.56.102/3306' && echo "3306 OPEN" || echo "3306 CLOSED"
```

> 3306 OPEN 이 나오면 방화벽 규칙 정상. 아무것도 설치하지 않고 확인하는 방법

> 프롬프트가 backend 인지 꼭 확인할 것

### 5) 재부팅 뒤 유지 확인

```bash
# 방화벽이 부팅 때 자동으로 켜지는지 확인
[root@dbserver1 ~]# systemctl is-enabled firewalld
```

> enabled 가 나오면 성공

```bash
# 영구 저장된 규칙 확인
[root@dbserver1 ~]# firewall-cmd --permanent --list-all
```

> services : ssh, rich rules 에 10.10.56.101 · 3306 이 보이면 성공

## 5. 서버 기본 점검

- 시간대, 로그 보관, 문자셋처럼 뒤 작업의 바탕이 되는 값을 먼저 맞춥니다.

### 1) 시간대 및 시간 동기화 확인

```bash
# 서버 시간대와 시간 동기화 상태를 확인한다
[root@dbserver1 ~]# timedatectl
```

> Time zone 이 Asia/Seoul (KST, +0900) 이어야 한다. 축제 날짜 검색(오늘 열리는 축제 등)이 정확하려면 필요

> System clock synchronized: yes 이면 인터넷 시간과 자동 동기화 중

### 2) 저널 로그 영구 저장 설정

```bash
# 로그 저장 폴더가 있는지 확인한다
[root@dbserver1 ~]# ls /var/log/journal
```

> 폴더가 없으면 재부팅할 때 로그가 사라진다

```bash
# 로그를 디스크에 영구 저장하도록 폴더를 만든다
[root@dbserver1 ~]# mkdir -p /var/log/journal
[root@dbserver1 ~]# systemd-tmpfiles --create --prefix /var/log/journal
# 저널 서비스를 재시작한다
[root@dbserver1 ~]# systemctl restart systemd-journald
# 메모리에 있던 로그를 디스크로 옮긴다
[root@dbserver1 ~]# journalctl --flush
# 폴더와 사용량을 확인한다
[root@dbserver1 ~]# ls /var/log/journal
[root@dbserver1 ~]# journalctl --disk-usage
```

> 폴더 안에 영문 · 숫자 이름의 폴더가 생기면 성공

> 활용: journalctl -u mariadb --since today 로 서비스별 로그를 본다 (q 로 나가기)

### 3) MariaDB 문자셋 utf8mb4 설정

```bash
# 현재 서버 문자셋을 확인한다
[root@dbserver1 ~]# mariadb -u root -p -e "SHOW VARIABLES LIKE 'character_set_server'; SHOWVARIABLES LIKE 'collation_server';"
```

> 기본값은 latin1 (한글 저장 불가)

```bash
# /etc/my.cnf.d/99-utf8mb4.cnf 를 만든다 (서버 · 클라이언트 기본 문자셋을 utf8mb4 로)
[root@dbserver1 ~]# cat > /etc/my.cnf.d/99-utf8mb4.cnf << 'EOF'
  > [mysqld]
  > character-set-server = utf8mb4
  > collation-server = utf8mb4_unicode_ci
  >
  > [client]
  > default-character-set = utf8mb4
  > EOF
# 설정을 적용한다
[root@dbserver1 ~]# systemctl restart mariadb
```

> 재시작하는 몇 초 동안 접속이 끊긴다

```bash
# tourdb 의 정렬 규칙을 서버와 같게 맞춘다
[root@dbserver1 ~]# mariadb -u root -p -e "ALTER DATABASE tourdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

> JOIN 할 때 Illegal mix of collations 에러를 막는다

```bash
# 문자셋과 DB 정의를 확인한다
[root@dbserver1 ~]# mariadb -u root -p -e "SHOW VARIABLES LIKE 'character_set%'; SHOW CREATEDATABASE tourdb;"
```

> server, client, connection, database 가 utf8mb4 이면 성공

> filesystem = binary, system = utf8mb3 는 원래 값이라 정상

## 6. 백업 설정

- tourdb 를 DB 와 다른 디스크(/BACKUP)에 매일 백업하고, 백업 파일로 실제 복구가 되는지까지 확인합니다.

### 1) 백업 저장 위치 및 접속 확인

```bash
# 백업 전용 디스크를 확인한다
[root@dbserver1 ~]# df -h | grep -i backup
```

> /BACKUP 은 DB 와 다른 디스크(/dev/sda4)

```bash
# OS root 계정이 비밀번호 없이 MariaDB 에 접속되는지 확인한다
[root@dbserver1 ~]# mariadb -e "SELECT CURRENT_USER();"
```

> root@localhost 가 나오면 자동 백업 때 비밀번호가 필요 없다

```bash
# 백업 폴더를 만들고 root 만 접근하게 한다
[root@dbserver1 ~]# mkdir -p /BACKUP/mariadb
[root@dbserver1 ~]# chmod 700 /BACKUP/mariadb
```

### 2) 수동 백업

```bash
# tourdb 를 백업해 gzip 으로 압축한다
[root@dbserver1 ~]# mariadb-dump --single-transaction --routines --triggers --events --databases tourdb | gzip > /BACKUP/mariadb/tourdb_$(date +%F_%H%M).sql.gz
```

> --single-transaction : 서비스 중단 없이 일관된 상태로 백업

> --routines --triggers --events : 프로시저 · 트리거까지 포함

> --databases : 복구할 때 CREATE DATABASE 포함

```bash
# 백업 파일을 확인한다
[root@dbserver1 ~]# ls -lh /BACKUP/mariadb
[root@dbserver1 ~]# zcat /BACKUP/mariadb/tourdb_*.sql.gz | head -20
```

### 3) 자동 백업 스크립트 및 cron 등록

```bash
# /usr/local/bin/backup_tourdb.sh 를 만든다 (자동 백업 스크립트)
[root@dbserver1 ~]# cat > /usr/local/bin/backup_tourdb.sh << 'EOF'
  > #!/bin/bash
  > set -o pipefail
  > umask 077
  > BACKUP_DIR=/BACKUP/mariadb
  > LOG=$BACKUP_DIR/backup.log
  > FILE=$BACKUP_DIR/tourdb_$(date +%F_%H%M).sql.gz
  > if mariadb-dump --single-transaction --routines --triggers --events --databases tourdb |gzip > "$FILE"; then
  >   echo "$(date '+%F %T') OK   $FILE" >> "$LOG"
  > else
  >   echo "$(date '+%F %T') FAIL $FILE" >> "$LOG"
  >   rm -f "$FILE"
  > fi
  > find "$BACKUP_DIR" -name 'tourdb_*.sql.gz' -mtime +7 -delete
  > EOF
```

> 성공 / 실패를 backup.log 에 기록하고, 실패하면 파일을 지운다

> 7일 지난 백업은 자동으로 지운다

> umask 077 : 백업 파일을 root 만 읽을 수 있게 한다

```bash
# 스크립트를 root 만 실행하게 한다
[root@dbserver1 ~]# chmod 700 /usr/local/bin/backup_tourdb.sh
# 매일 12:30 에 실행되도록 cron 에 등록한다
[root@dbserver1 ~]# echo '30 12 * * * root /usr/local/bin/backup_tourdb.sh' > /etc/cron.d/backup_tourdb
[root@dbserver1 ~]# cat /etc/cron.d/backup_tourdb
```

> VM 이 강의실 PC 라 밤에는 꺼져 있으므로 수업 시간대로 잡았다

```bash
# 직접 실행해 본다
[root@dbserver1 ~]# /usr/local/bin/backup_tourdb.sh
[root@dbserver1 ~]# ls -lh /BACKUP/mariadb
[root@dbserver1 ~]# cat /BACKUP/mariadb/backup.log
```

> backup.log 에 OK, 파일 권한이 -rw------- 이면 성공

### 4) 복구 테스트 (9번 이후 실행)

- search_logs 테이블과 gen_sample_search_logs 프로시저가 필요하므로 9장 · 15쪽까지 마친 뒤에 합니다.
- 실제로도 9장 4) · 17쪽 직후에 진행했습니다.

```bash
# 현재 상태로 백업하고, 가장 최근 백업 파일 이름을 변수에 담는다
[root@dbserver1 ~]# /usr/local/bin/backup_tourdb.sh
[root@dbserver1 ~]# LATEST=$(ls -t /BACKUP/mariadb/tourdb_*.sql.gz | head -1)
[root@dbserver1 ~]# echo $LATEST
[root@dbserver1 ~]# tail -1 /BACKUP/mariadb/backup.log
# 백업 안에 테이블 · 데이터 · 프로시저가 있는지 확인한다
[root@dbserver1 ~]# zcat $LATEST | grep -c 'INSERT INTO `search_logs`'
[root@dbserver1 ~]# zcat $LATEST | grep -E 'CREATE TABLE|PROCEDURE `gen'
# 사고 상황을 재현한다 (일부러 테이블 삭제)
[root@dbserver1 ~]# mariadb -e "DROP TABLE tourdb.search_logs;"
[root@dbserver1 ~]# mariadb -e "SHOW TABLES FROM tourdb;"
# 백업 파일로 복구한다
[root@dbserver1 ~]# zcat $LATEST | mariadb
# 복구된 것을 확인한다
[root@dbserver1 ~]# mariadb -e "SHOW TABLES FROM tourdb;"
[root@dbserver1 ~]# mariadb -e "SELECT COUNT(*) AS 복구된건수 FROM tourdb.search_logs;"
[root@dbserver1 ~]# mariadb -e "SELECT ROUTINE_NAME FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA='tourdb';"
[root@dbserver1 ~]# mariadb -e "SHOW GRANTS FOR 'tour_reader'@'10.10.56.101';"
```

> 테이블, 건수(5000), 프로시저, 권한이 모두 돌아오면 성공

## 7. 로그 및 모니터링 설정

- 느린 쿼리와 접속 · 구조 변경 기록을 파일로 남깁니다.
- 두 설정 모두 /etc/my.cnf.d/99-tourdb-logging.cnf 한 파일에 들어갑니다.

### 1) 느린 쿼리 로그

```bash
# 로그 폴더를 확인한다
[root@dbserver1 ~]# ls -ld /var/log/mariadb
```

> 소유자가 mysql 이어야 한다

```bash
# /etc/my.cnf.d/99-tourdb-logging.cnf 를 만든다 (느린 쿼리 로그 설정)
[root@dbserver1 ~]# cat > /etc/my.cnf.d/99-tourdb-logging.cnf << 'EOF'
  > [mysqld]
  > slow_query_log = 1
  > slow_query_log_file = /var/log/mariadb/mariadb-slow.log
  > long_query_time = 0.5
  > log_queries_not_using_indexes = 1
  > EOF
```

> slow_query_log = 1 : 느린 쿼리 기록 켜기

> long_query_time = 0.5 : 0.5초 넘게 걸리면 기록

> log_queries_not_using_indexes = 1 : 인덱스를 안 쓰는 쿼리도 기록

```bash
# 설정을 적용한다
[root@dbserver1 ~]# systemctl restart mariadb
# 1초 걸리는 쿼리를 실행해 로그에 남는지 확인한다
[root@dbserver1 ~]# mariadb -e "SHOW VARIABLES LIKE 'slow_query_log%'; SELECT SLEEP(1);"
[root@dbserver1 ~]# tail -5 /var/log/mariadb/mariadb-slow.log
```

### 2) 감사 로그(server_audit) 설정

- 감사 로그는 누가 언제 접속했는지, 테이블 · 계정을 만들거나 바꿨는지를 기록합니다.

```bash
# 1) 에서 만든 파일 끝([mysqld] 아래)에 감사 로그 설정을 덧붙인다
[root@dbserver1 ~]# cat >> /etc/my.cnf.d/99-tourdb-logging.cnf << 'EOF'
  > plugin_load_add = server_audit
  > server_audit_logging = ON
  > server_audit_events = CONNECT,QUERY_DDL,QUERY_DCL
  > server_audit_file_path = /var/log/mariadb/server_audit.log
  > server_audit_file_rotate_size = 10000000
  > server_audit_file_rotations = 5
  > EOF
```

> >> 는 덧붙이기. > 를 쓰면 느린 쿼리 설정이 지워진다

> plugin_load_add = server_audit : 감사 로그 플러그인 불러오기

> server_audit_logging = ON : 기록 켜기

> server_audit_events = CONNECT,QUERY_DDL,QUERY_DCL : 접속 / CREATE · ALTER · DROP / GRANT· REVOKE 만 기록

> server_audit_file_path : 저장 위치

> server_audit_file_rotate_size = 10000000 : 파일이 10MB 를 넘으면 새 파일로

> server_audit_file_rotations = 5 : 지난 파일은 5개까지 보관

```bash
# 설정을 적용한다
[root@dbserver1 ~]# systemctl restart mariadb
# 감사 로그가 켜졌는지 확인한다
[root@dbserver1 ~]# mariadb -e "SHOW VARIABLES LIKE 'server_audit_logging';"
```

> ON 이 나오면 성공

```bash
# 최근 기록 5줄을 본다
[root@dbserver1 ~]# tail -5 /var/log/mariadb/server_audit.log
# 접속 실패 기록의 건수를 센다
[root@dbserver1 ~]# grep -c FAILED_CONNECT /var/log/mariadb/server_audit.log
  > 3
# 접속 실패 기록을 자세히 본다 (맨 끝 숫자 = 에러 번호)
[root@dbserver1 ~]# grep FAILED_CONNECT /var/log/mariadb/server_audit.log
```

> 1698 (localhost, nobody) : DB1 안의 프로그램이 인증 없이 접속을 시도한 것 (감사 로그를 켠 직후)

> 1158 (10.10.56.101) 2건 : 백엔드가 연결만 열고 로그인 없이 닫은 것 (4장 4) · 10쪽 의 포트확인 방식)

> 비밀번호가 틀리면 1045 가 남는다. 1045 가 0건 = 비밀번호 틀린 접속은 없었다

## 8. CSV 적재 준비

- 공공데이터 CSV 를 넣기 전에 폴더와 적재 설정을 확인하고, 한글 CSV 로 미리 연습합니다.

### 1) CSV 폴더 생성 및 적재 설정 확인

```bash
# CSV 파일 보관 폴더를 만들고 root 만 접근하게 한다
[root@dbserver1 ~]# mkdir -p /data/csv
[root@dbserver1 ~]# chmod 700 /data/csv
# 적재 관련 설정을 확인한다
[root@dbserver1 ~]# mariadb -e "SHOW VARIABLES LIKE 'local_infile'; SHOW VARIABLES LIKE 'secure_file_priv';"
```

> local_infile = ON : LOAD DATA LOCAL 사용 가능

> secure_file_priv = 빈 값 : 파일 위치 제한 없음

### 2) 한글 CSV 적재 리허설

```bash
# /data/csv/test.csv 를 만든다 (테스트용 한글 CSV)
[root@dbserver1 ~]# cat > /data/csv/test.csv << 'EOF'
  > name,region,start_date
  > 가상 커피축제,강원,2026-10-02
  > 가상 바다축제,부산,2026-07-10
  > EOF
# 파일 인코딩을 확인한다
[root@dbserver1 ~]# file -i /data/csv/test.csv
```

> charset=utf-8 이어야 한다

> 공공데이터 CSV 는 EUC-KR 인 경우가 많다. 그때는 iconv -f CP949 -t UTF-8 원본.csv > 변환.csv

```bash
# 작업용 계정으로 접속한다
[root@dbserver1 ~]# mariadb --local-infile=1 -u tour_admin -p tourdb
```

> --local-infile=1 : 파일 넣기 허용

```bash
# 테스트 테이블을 만든다
MariaDB [tourdb]> CREATE TABLE load_test (name VARCHAR(100), region VARCHAR(20), start_dateDATE);
# CSV 를 적재한다
MariaDB [tourdb]> LOAD DATA LOCAL INFILE '/data/csv/test.csv'
    INTO TABLE load_test
    CHARACTER SET utf8mb4
    FIELDS TERMINATED BY ','
    LINES TERMINATED BY '\n'
    IGNORE 1 LINES;
```

> CHARACTER SET utf8mb4 : 한글 인코딩으로 읽기

> IGNORE 1 LINES : 첫 줄(칸 이름) 건너뛰기

```bash
# 들어간 값을 확인한다
MariaDB [tourdb]> SELECT * FROM load_test;
```

> 한글이 깨지지 않으면 성공

```bash
# 테스트 테이블을 지운다
MariaDB [tourdb]> DROP TABLE load_test;
```

## 9. 검색 로그 테이블

- 사용자가 어떤 조건으로 검색했는지 기록하는 테이블입니다(개인정보 미수집).
- 지역 · 날짜별로 무엇을 찾는지 보는 검색 수요 분석의 원천 데이터가 됩니다.

### 1) 테이블 생성

```bash
# tour_admin 으로 접속한다
[root@dbserver1 ~]# mariadb -u tour_admin -p tourdb
# 검색 로그 테이블을 만든다
MariaDB [tourdb]> CREATE TABLE search_logs (
      log_id           BIGINT AUTO_INCREMENT PRIMARY KEY,
      searched_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
      target_type      ENUM('all','spot','festival') NOT NULL DEFAULT 'all',
      area_code        VARCHAR(10) NULL,
      category         VARCHAR(50) NULL,
      travel_date_from DATE         NULL,
      travel_date_to   DATE         NULL,
      crowd_pref       ENUM('any','low','normal') NOT NULL DEFAULT 'any',
      keyword          VARCHAR(100) NULL,
      result_count     INT          NULL,
      anon_id          VARCHAR(64) NULL,
      CONSTRAINT chk_travel_dates CHECK (travel_date_to IS NULL OR travel_date_from IS NULL
OR travel_date_to >= travel_date_from),
      INDEX idx_searched_at (searched_at),
      INDEX idx_area_travel (area_code, travel_date_from)
    ) ENGINE=InnoDB COMMENT='검색 로그 (개인정보 미수집)';
```

> result_count = 0 : 수요는 있는데 공급이 없는 지역 · 날짜 분석에 쓴다

> CHECK : 여행 종료일이 시작일보다 빠르면 저장을 거부한다

> INDEX : 날짜별 집계, 지역 · 여행일 집계 속도를 높인다

```bash
# 구조를 확인한다
MariaDB [tourdb]> DESC search_logs;
```

> Key 칸의 MUL = 인덱스가 걸린 칸

### 2) 기록 및 제약조건 테스트

```bash
# 정상 값을 한 건 넣는다
MariaDB [tourdb]> INSERT INTO search_logs (target_type, area_code, travel_date_from, travel_date_to, crowd_pref, result_count)VALUES ('festival', '32', '2026-11-14', '2026-11-15', 'low', 3);
```

> Query OK 가 나오면 성공

```bash
# 날짜를 거꾸로 넣어 본다
MariaDB [tourdb]> INSERT INTO search_logs (travel_date_from, travel_date_to)
    VALUES ('2026-11-15', '2026-11-14');
```

> CONSTRAINT chk_travel_dates failed 로 거부되는 것이 정상

```bash
# 들어간 값을 확인한다
MariaDB [tourdb]> SELECT * FROM search_logs;
```

> searched_at 이 자동으로 기록된다

> 칸이 많으면 ; 대신 \G 로 세로 출력

```bash
# 테스트 데이터를 비운다
MariaDB [tourdb]> TRUNCATE TABLE search_logs;
```

### 3) Backend 기록 권한 부여

```bash
# Backend 계정이 search_logs 에만 기록(INSERT)할 수 있게 한다
MariaDB [tourdb]> GRANT INSERT ON tourdb.search_logs TO 'tour_reader'@'10.10.56.101';
MariaDB [tourdb]> FLUSH PRIVILEGES;
```

> root 로 접속해서 실행한다 (tour_admin 이 아님)

> 다른 테이블은 계속 조회(SELECT)만 가능 → 최소 권한 원칙

```bash
# 권한을 확인한다
MariaDB [tourdb]> SHOW GRANTS FOR 'tour_reader'@'10.10.56.101';
```

- 권한은 있지만 지금 검색은 search_logs 에 쓰지 않습니다.
- 사이트에서 서울을 검색한 뒤에도 .102 의 GTID · search_logs 건수(100,000) · 마지막
searched_at(2026-11-06 21:05)이 그대로였습니다.

- search_logs 는 아래 4) 에서 넣은 표본 자료입니다.

### 4) 샘플 검색 로그 생성(프로시저)

- 실제 사용자가 없으므로 「20~30대 주말 여행 검색」을 가정한 가상 데이터를 만듭니다.
- 규칙은 서울 · 부산 · 강원 · 제주 가중치 높임 / 80% 토요일 출발 / 10% 결과 0건 / 최근 30일 검색입니다.

```bash
# 샘플 로그를 n 건 만드는 프로시저를 등록한다
MariaDB [tourdb]> DELIMITER //
MariaDB [tourdb]> CREATE PROCEDURE gen_sample_search_logs(IN n INT)
    BEGIN
      DECLARE i INT DEFAULT 0;
      DECLARE d DATE;
      START TRANSACTION;
      WHILE i < n DO
        SET d = DATE_ADD(CURDATE(), INTERVAL FLOOR(RAND()*60) DAY);
        IF RAND() < 0.8 THEN
           SET d = DATE_ADD(d, INTERVAL (7 - DAYOFWEEK(d)) DAY);
        END IF;
        INSERT INTO search_logs
           (searched_at, target_type, area_code, travel_date_from, travel_date_to, crowd_pre
f, result_count, anon_id)
        VALUES (
           DATE_SUB(NOW(), INTERVAL FLOOR(RAND()*30*24*60) MINUTE),
           ELT(1 + FLOOR(RAND()*3), 'all', 'spot', 'festival'),
           ELT(1 + FLOOR(RAND()*25),
               '1','1','1','1','6','6','6','32','32','32','39','39','39',
               '2','3','4','5','7','8','31','33','34','35','36','38'),
           d,
           DATE_ADD(d, INTERVAL FLOOR(RAND()*2) DAY),
           ELT(1 + FLOOR(RAND()*3), 'any', 'low', 'normal'),
           IF(RAND() < 0.1, 0, 1 + FLOOR(RAND()*15)),
           CONCAT('sample_', LPAD(FLOOR(RAND()*800), 4, '0'))
        );
        SET i = i + 1;
      END WHILE;
      COMMIT;
    END //
MariaDB [tourdb]> DELIMITER ;
```

> DELIMITER // : 프로시저 안의 ; 에서 끊기지 않도록 종료 기호를 잠깐 바꾼다

> START TRANSACTION ~ COMMIT : 한 번에 저장해서 빠르게

> anon_id 를 sample_ 로 시작하게 했다. 나중에 DELETE ... WHERE anon_id LIKE 'sample_%' 로 지울 수 있다

```bash
# 5,000건을 만든다
MariaDB [tourdb]> CALL gen_sample_search_logs(5000);
# 전체 / 토요일 출발 / 결과 0건 수를 확인한다
MariaDB [tourdb]> SELECT COUNT(*) AS 전체,
           SUM(DAYOFWEEK(travel_date_from) = 7) AS 토요일출발,
           SUM(result_count = 0) AS 결과0건
    FROM search_logs;
# 인기 지역 TOP 5 를 본다
MariaDB [tourdb]> SELECT area_code, COUNT(*) AS 검색수
    FROM search_logs
    GROUP BY area_code
    ORDER BY 검색수 DESC
    LIMIT 5;
```

## 10. 불필요한 서비스 정리

- DB 서버에 필요 없는 서비스를 끄고 방화벽에서도 뺍니다.

### 1) 열린 포트 확인

```bash
# DB1 에서 접속을 받고 있는 프로그램 목록을 본다
[root@dbserver1 ~]# ss -tlnp
```

> 22 sshd / 3306 mariadbd 외에 불필요한 것이 있는지 본다

> 631 cupsd(프린터), 9090 cockpit(웹 관리) → DB 서버에 불필요

> 4330 · 44321 pmlogger · pmcd(성능 기록) → 방화벽에 막혀 있고 모니터링용으로 유지

### 2) 서비스 중지 및 방화벽 정리

```bash
# 프린터 서비스를 중지하고 부팅 때 자동 시작을 해제한다
[root@dbserver1 ~]# systemctl disable --now cups.service cups.socket cups.path
# 웹 관리 콘솔(cockpit)을 중지한다
[root@dbserver1 ~]# systemctl disable --now cockpit.socket
# 방화벽에서 불필요한 서비스를 뺀다
[root@dbserver1 ~]# firewall-cmd --permanent --remove-service=cockpit
[root@dbserver1 ~]# firewall-cmd --permanent --remove-service=dhcpv6-client
[root@dbserver1 ~]# firewall-cmd --reload
```

> ssh 는 절대 빼지 않는다

```bash
# 방화벽과 포트를 다시 확인한다
[root@dbserver1 ~]# firewall-cmd --list-all
[root@dbserver1 ~]# ss -tlnp
```

> services 에 ssh 만 남고, rich rules 에 3306 규칙이 그대로 있으면 성공

## 11. 현황 점검 스크립트

- 명령 하나로 DB1 상태(서버, 서비스, 방화벽, 포트, 디스크, 테이블, 계정, 백업, 로그)를 한 화면에출력합니다.

### 1) 스크립트 생성 및 실행

```bash
# /usr/local/bin/db1_status.sh 를 만든다 (현황 점검 스크립트)
[root@dbserver1 ~]# cat > /usr/local/bin/db1_status.sh << 'EOF'
  > #!/bin/bash
  > echo "========== DB1 현황 $(date '+%F %T') =========="
  > echo "[서버]"
  > echo " $(hostname) / $(hostname -I | awk '{print $2}')"
  > echo "[서비스]"
  > for s in mariadb firewalld crond; do
  >   printf " %-10s %s\n" "$s" "$(systemctl is-active $s)"
  > done
  > echo "[방화벽]"
  > echo " services : $(firewall-cmd --list-services)"
  > firewall-cmd --list-rich-rules | sed 's/^/ /'
  > echo "[열린 포트]"
  > ss -tlnp | grep -E ':(22|3306) ' | awk '{print " "$4}'
  > echo "[디스크]"
  > df -h / /BACKUP | awk 'NR>1 {print " "$6" 사용 "$5" 남음 "$4}'
  > echo "[tourdb 테이블 / 행 수]"
  > mariadb -N -B -e "SELECT CONCAT(' ', table_name, ' ', table_rows) FROM information_sch
  ema.tables WHERE table_schema='tourdb';"
  > echo "[계정]"
  > mariadb -N -B -e "SELECT CONCAT(' ', user, '@', host) FROM mysql.user WHERE user LIKE
  'tour%';"
  > echo "[최근 백업]"
  > tail -1 /BACKUP/mariadb/backup.log | sed 's/^/ /'
  > echo "[로그]"
  > echo " 느린 쿼리 기록 : $(grep -c '^# Query_time' /var/log/mariadb/mariadb-slow.log 2>/dev/null) 건"
  > echo " 접속 실패 기록 : $(grep -c FAILED_CONNECT /var/log/mariadb/server_audit.log 2>/dev/null) 건"
  > echo "================================================="
  > EOF
```

> mariadb -N -B : 칸 이름 · 테두리 없이 값만 출력

```bash
# 스크립트를 root 만 실행하게 한다
[root@dbserver1 ~]# chmod 700 /usr/local/bin/db1_status.sh
# 실행한다 (매일 작업을 시작할 때 점검용)
[root@dbserver1 ~]# db1_status.sh
```

> 테이블 행 수는 MariaDB 추정값이다. 정확한 건수는 SELECT COUNT(*) 로 확인한다

```bash
# (추가) 뷰의 행 수가 NULL 로 나오는 것을 (뷰) 로 표시하게 고친다
[root@dbserver1 ~]# sed -i "s/table_rows) FROM/IFNULL(table_rows, '(뷰)')) FROM/" /usr/local/bin/db1_status.sh
```

> 원인: 뷰는 행 수가 없어서 NULL 로 출력된다 → 조치: IFNULL 로 바꿔 (뷰) 로 표시

## 12. 인덱스 성능 비교

- 같은 조건의 쿼리를 인덱스 없이 / 인덱스를 써서 실행해 차이를 숫자로 확인합니다.

### 1) 테스트 데이터 10만 건 준비

```bash
# 샘플 로그를 95,000건 더 만들어 10만 건으로 늘린다
MariaDB [tourdb]> CALL gen_sample_search_logs(95000);
MariaDB [tourdb]> SELECT COUNT(*) FROM search_logs;
```

> 5,000건으로는 차이가 안 보인다

### 2) 인덱스 없이 vs 인덱스 사용

- 비교 조건은 「강원(32)을 11/14~11/30 에 가려고 검색한 건수」입니다.

```bash
# [인덱스 없이] IGNORE INDEX 로 일부러 인덱스를 무시하고 실행 계획을 본다
MariaDB [tourdb]> EXPLAIN SELECT COUNT(*) FROM search_logs IGNORE INDEX (idx_area_travel)
    WHERE area_code = '32' AND travel_date_from BETWEEN '2026-11-14' AND '2026-11-30';
# [인덱스 없이] 같은 쿼리를 실제로 실행한다
MariaDB [tourdb]> SELECT COUNT(*) FROM search_logs IGNORE INDEX (idx_area_travel)
    WHERE area_code = '32' AND travel_date_from BETWEEN '2026-11-14' AND '2026-11-30';
```

> 결과: type ALL / key NULL / rows 99,638 / 0.055초

```bash
# [인덱스 사용] 복합 인덱스 idx_area_travel (area_code, travel_date_from) 로 실행 계획을 본다
MariaDB [tourdb]> EXPLAIN SELECT COUNT(*) FROM search_logs
    WHERE area_code = '32' AND travel_date_from BETWEEN '2026-11-14' AND '2026-11-30';
# [인덱스 사용] 같은 쿼리를 실제로 실행한다
MariaDB [tourdb]> SELECT COUNT(*) FROM search_logs
    WHERE area_code = '32' AND travel_date_from BETWEEN '2026-11-14' AND '2026-11-30';
```

> 결과: type range / key idx_area_travel / rows 4,048 / 0.006초

> Using index : 테이블을 읽지 않고 인덱스만으로 답을 낸다 (커버링 인덱스)

> 정리: 검사 행 약 25배 감소, 실행 시간 약 9배 단축, 결과(4048)는 동일

## 13. 분석 뷰

- 자주 쓰는 분석 쿼리에 이름을 붙여 뷰(VIEW)로 저장합니다.
- 뷰는 가상 테이블이라 조회할 때마다 최신 결과를 계산합니다.

### 1) 지역별 검색 수요(v_area_demand)

- 지역별 검색 수요, 결과 0건(채워지지 않은 수요) 비율, 주말 여행 비율, 수요 순위를 냅니다.

```bash
# 지역별 검색 수요 뷰를 만든다
MariaDB [tourdb]> CREATE OR REPLACE VIEW v_area_demand AS
    SELECT
      area_code,
      CASE area_code
        WHEN '1' THEN '서울' WHEN '2' THEN '인천' WHEN '3' THEN '대전' WHEN '4' THEN '대구'
        WHEN '5' THEN '광주' WHEN '6' THEN '부산' WHEN '7' THEN '울산' WHEN '8' THEN '세종'
        WHEN '31' THEN '경기' WHEN '32' THEN '강원' WHEN '33' THEN '충북' WHEN '34' THEN '충
남'
        WHEN '35' THEN '경북' WHEN '36' THEN '경남' WHEN '37' THEN '전북' WHEN '38' THEN '전
남'
        WHEN '39' THEN '제주' ELSE '기타'
      END AS area_name,
      COUNT(*)                                            AS search_cnt,
      SUM(result_count = 0)                               AS no_result_cnt,
      ROUND(SUM(result_count = 0) / COUNT(*) * 100, 1)    AS no_result_pct,
      ROUND(SUM(DAYOFWEEK(travel_date_from) IN (1, 7)) / COUNT(*) * 100, 1) AS weekend_pct,
      RANK() OVER (ORDER BY COUNT(*) DESC)                AS demand_rank
    FROM search_logs
    GROUP BY area_code;
```

> RANK() OVER : 윈도우 함수. 검색 수 기준 순위

> 지역 이름은 팀 지역 테이블이 생기면 JOIN 으로 바꿀 예정

```bash
# 뷰를 조회한다
MariaDB [tourdb]> SELECT * FROM v_area_demand ORDER BY demand_rank;
```

> Backend 는 이 한 줄로 차트용 데이터를 얻는다

### 2) 다가오는 주 방문 예정 수요(v_upcoming_demand)

- 사용자가 「가려는 날짜」로 검색한 기록을 주 단위로 집계해 미래 방문 수요를 봅니다.
- 범위는 다음 주 월요일부터 온전한 8주입니다(이번 주처럼 잘린 주는 빼서 착시를 막음).

```bash
# 다가오는 8주 방문 예정 수요 뷰를 만든다
MariaDB [tourdb]> CREATE OR REPLACE VIEW v_upcoming_demand AS
    SELECT
       area_code,
       week_start,
       plan_cnt,
       LAG(plan_cnt) OVER (PARTITION BY area_code ORDER BY week_start) AS prev_week_cnt,
       plan_cnt - LAG(plan_cnt) OVER (PARTITION BY area_code ORDER BY week_start) AS diff_cnt
    FROM (
       SELECT
         area_code,
         DATE_SUB(travel_date_from, INTERVAL WEEKDAY(travel_date_from) DAY) AS week_start,
         COUNT(*) AS plan_cnt
       FROM search_logs
       WHERE travel_date_from >= CURDATE() + INTERVAL (7 - WEEKDAY(CURDATE())) DAY
         AND travel_date_from < CURDATE() + INTERVAL (7 - WEEKDAY(CURDATE())) DAY + INTERVAL
8 WEEK
       GROUP BY area_code, week_start
    ) w;
```

> 7 - WEEKDAY(CURDATE()) : 다음 주 월요일까지 남은 날 수

> LAG() OVER (PARTITION BY area_code ...) : 지역별로 「바로 전 주」 값을 가져와 증감을 계산

```bash
# 강원(32)의 앞으로 8주 방문 예정 수요를 본다
MariaDB [tourdb]> SELECT * FROM v_upcoming_demand
    WHERE area_code = '32'
    ORDER BY week_start;
```

## 14. 원본 적재 스크립트

- CSV 를 받으면 한 줄 명령으로 원본(raw_) 테이블에 넣기 위한 스크립트입니다.
- 인코딩 변환(EUC-KR → UTF-8) → BOM · 윈도우 줄바꿈 제거 → 첫 줄로 테이블 생성(전부 TEXT) → LOADDATA 로 적재 → 이력 기록 순서로 일합니다.

### 1) 스크립트 생성

```bash
# /usr/local/bin/load_raw.sh 를 열고 아래 내용을 붙여 넣는다
[root@dbserver1 ~]# vi /usr/local/bin/load_raw.sh
  > #!/bin/bash
  > # 원본 적재 스크립트 : CSV 파일을 tourdb 의 원본(raw_) 테이블로 그대로 적재
  > # 사용법 : load_raw.sh <CSV파일경로> <raw_테이블명>
  > set -euo pipefail
  > DB=tourdb
  > FILE="${1:-}"; TABLE="${2:-}"
  >
  > # 1) 입력 확인
  > if [ -z "$FILE" ] || [ -z "$TABLE" ]; then
  >   echo "사용법: load_raw.sh <CSV파일> <raw_테이블명>"; exit 1
  > fi
  > [ -f "$FILE" ] || { echo "[에러] 파일이 없음: $FILE"; exit 1; }
  > [[ "$TABLE" =~ ^raw_[a-z0-9_]+$ ]] || { echo "[에러] 테이블명은 raw_ 로 시작, 영문 소문자·숫자·_ 만"; exit 1; }
  > EXISTS=$(mariadb -N -B -e "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='$DB' AND table_name='$TABLE';")
  > [ "$EXISTS" = "0" ] || { echo "[에러] 이미 있는 테이블: $TABLE (다시 넣으려면 먼저 DROP TABLE)"; exit 1; }
  >
  > # 2) 인코딩 변환 (EUC-KR/CP949 → UTF-8), BOM·윈도우 줄바꿈 제거
  > WORK=/data/csv/.work; mkdir -p "$WORK"; chmod 700 "$WORK"
  > TMP="$WORK/$TABLE.csv"
  > ENC=$(file -b --mime-encoding "$FILE")
  > case "$ENC" in
  >   utf-8|us-ascii) cp "$FILE" "$TMP" ;;
  >   *) iconv -f CP949 -t UTF-8 "$FILE" > "$TMP" ;;
  > esac
  > sed -i '1s/^\xEF\xBB\xBF//; s/\r$//' "$TMP"
  > [ -n "$(tail -c 1 "$TMP")" ] && echo >> "$TMP"   # 파일 끝 줄바꿈 없으면 추가
  > # 3) 첫 줄(칸 이름)으로 테이블 구조 만들기 (원본이므로 모든 칸 TEXT)
  > HEADER=$(head -1 "$TMP")
  > COLDEF=$(echo "$HEADER" | awk -F',' '{for(i=1;i<=NF;i++){c=$i; gsub(/^[ "]+|[ "]+$/,"",c); gsub(/`/,"",c); printf "%s`%s` TEXT", (i>1?", ":""), c}}')
  > COLLIST=$(echo "$HEADER" | awk -F',' '{for(i=1;i<=NF;i++){c=$i; gsub(/^[ "]+|[ "]+$/,"",c); gsub(/`/,"",c); printf "%s`%s`", (i>1?", ":""), c}}')
  > NCOL=$(echo "$HEADER" | awk -F',' '{print NF}')
  >
  > # 4) 적재 이력 테이블 (없으면 생성)
  > mariadb "$DB" -e "CREATE TABLE IF NOT EXISTS raw_load_log (
  >   log_id BIGINT AUTO_INCREMENT PRIMARY KEY,
  >   table_name VARCHAR(64) NOT NULL,
  >   file_name VARCHAR(255) NOT NULL,
  >   src_encoding VARCHAR(32),
  >   col_cnt INT, file_lines INT, loaded_rows INT, warnings INT,
  >   loaded_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
  > ) COMMENT='원본 적재 이력';"
  >
  > # 5) 원본 테이블 생성 + 적재
  > mariadb "$DB" -e "CREATE TABLE \`$TABLE\` (raw_id BIGINT AUTO_INCREMENT PRIMARY KEY, $COLDEF) COMMENT='원본: $(basename "$FILE")';"
  > WARN=$(mariadb --local-infile=1 -N -B "$DB" -e "LOAD DATA LOCAL INFILE '$TMP' INTO TABLE\`$TABLE\` CHARACTER SET utf8mb4 FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '\"' LINES TERMINATED BY '\n' IGNORE 1 LINES ($COLLIST); SELECT @@warning_count;")
  > ROWS=$(mariadb -N -B "$DB" -e "SELECT COUNT(*) FROM \`$TABLE\`;")
  > FILE_LINES=$(( $(wc -l < "$TMP") - 1 ))
  >
  > # 6) 이력 기록 + 결과 출력
  > mariadb "$DB" -e "INSERT INTO raw_load_log (table_name, file_name, src_encoding, col_cnt, file_lines, loaded_rows, warnings) VALUES ('$TABLE', '$(basename "$FILE")', '$ENC', $NCOL, $FILE_LINES, $ROWS, $WARN);"
  > echo "========== 원본 적재 완료 =========="
  > echo " 파일          : $(basename "$FILE") (원본 인코딩: $ENC)"
  > echo " 테이블        : $TABLE (칸 $NCOL 개)"
  > echo " 파일 줄 수 : $FILE_LINES"
  > echo " 적재 건수 : $ROWS"
  > echo " 경고          : $WARN"
  > echo "===================================="
```

> 주의: 줄 수 변수 이름을 LINES 로 하면 안 된다. bash 가 터미널 줄 수로 쓰는 예약 변수라 65 같은엉뚱한 값이 나온다 → FILE_LINES 로 바꿨다

```bash
# 스크립트를 root 만 실행하게 한다
[root@dbserver1 ~]# chmod 700 /usr/local/bin/load_raw.sh
```

### 2) 테스트(EUC-KR + 윈도우 줄바꿈 + 값 안의 쉼표)

- 공공데이터 CSV 에서 흔한 문제 3가지(① EUC-KR 인코딩 ② 윈도우 줄바꿈(\r\n) ③ 값 안의 쉼표)를 일부러 넣은 가짜 파일로 확인합니다.

```bash
# CSV 폴더로 이동한다
[root@dbserver1 ~]# cd /data/csv
# 테스트 파일을 만든다
[root@dbserver1 csv]# printf '축제명,개최장소,시작일\n"서울, 빛초롱 축제",청계천,2026-11-14\n강릉 커피축제,강릉시,2026-10-23\n' > test_utf8.csv
```

> 첫 번째 값 안에 쉼표가 있어서 따옴표로 감쌌다

```bash
# 공공데이터처럼 EUC-KR 인코딩 + 윈도우 줄바꿈으로 바꾼다
[root@dbserver1 csv]# iconv -f UTF-8 -t CP949 test_utf8.csv | sed 's/$/\r/' > test_euckr.csv
# 인코딩을 확인한다
[root@dbserver1 csv]# file test_euckr.csv
  > CSV ISO-8859 text
```

> UTF-8 이 아님(EUC-KR)을 확인

```bash
# 줄 끝 기호를 확인한다
[root@dbserver1 csv]# cat -A test_euckr.csv
```

> 줄 끝이 ^M$ 이면 윈도우 줄바꿈

```bash
# 적재한다
[root@dbserver1 csv]# /usr/local/bin/load_raw.sh /data/csv/test_euckr.csv raw_test
```

> 파일 줄 수 2 / 적재 건수 2 / 경고 0 이면 성공

> 원본 인코딩이 iso-8859-1 로 표시된다. file 이 EUC-KR 을 못 알아본 것

> 스크립트는 UTF-8 이 아니면 CP949 로 변환하므로 정상

```bash
# 들어간 값을 확인한다
[root@dbserver1 csv]# mariadb tourdb -e "SELECT * FROM raw_test;"
```

> 한글이 안 깨지고 '서울, 빛초롱 축제' 가 칸 하나에 통째로 들어가면 성공

```bash
# 줄 끝에 \r 이 남지 않았는지 길이로 확인한다
[root@dbserver1 csv]# mariadb tourdb -e "SELECT LENGTH(시작일) FROM raw_test;"
```

> 10 이면 성공 (\r 이 남아 있으면 11)

```bash
# 적재 이력을 확인한다
[root@dbserver1 csv]# mariadb tourdb -e "SELECT * FROM raw_load_log;"
```

> 적재 이력이 1줄 있으면 성공

```bash
# 같은 명령을 한 번 더 실행해 중복 적재가 막히는지 확인한다
[root@dbserver1 csv]# /usr/local/bin/load_raw.sh /data/csv/test_euckr.csv raw_test
  > [에러] 이미 있는 테이블: raw_test
```

> 실수로 두 번 넣어 데이터가 2배가 되는 것을 막는다

```bash
# 테스트 흔적을 지운다
[root@dbserver1 csv]# mariadb tourdb -e "DROP TABLE raw_test; DELETE FROM raw_load_log WHEREtable_name='raw_test';"
[root@dbserver1 csv]# rm -f test_utf8.csv test_euckr.csv
[root@dbserver1 csv]# mariadb tourdb -e "SHOW TABLES;"
```

> raw_test 가 없으면 성공

## 15. 축제 원본 적재

### 1) CSV 받기 → DB1 으로 옮기기

```bash
# 자료: 전국문화축제표준데이터 (data.go.kr 15013104) → 파일 다운로드에서 CSV 를 받는다
```

> 윈도우에서 이름을 festival_std.csv 로 바꾼다 (한글 파일명은 리눅스에서 불편)

> 윈도우는 확장자를 숨겨서 festival_std.csv.csv 처럼 두 번 붙을 수 있다

> 한셀 · 엑셀로 열고 저장하면 날짜 · 0 으로 시작하는 값이 바뀔 수 있다. 원본은 열지 않는다

```bash
# MobaXterm 왼쪽 SFTP 패널(프론트 서버)의 /tmp 로 파일을 끌어다 놓는다
# 프론트 서버의 파일을 DB1 으로 복사해 온다 (가져오면서 이름도 정리한다)
[root@dbserver1 ~]# scp root@10.10.56.100:/tmp/festival_std.csv.csv /data/csv/festival_std.csv
# 파일 크기를 확인한다
[root@dbserver1 ~]# ls -l /data/csv/
  > 447,632 바이트
# 파일 인코딩을 확인한다
[root@dbserver1 ~]# file /data/csv/festival_std.csv
  > CSV ISO-8859 text
```

> ISO-8859 로 나오면 EUC-KR 파일이다

```bash
# 줄 수를 센다
[root@dbserver1 ~]# wc -l /data/csv/festival_std.csv
  > 1372
# UTF-8 로 변환해 앞 3줄을 본다
[root@dbserver1 ~]# iconv -f CP949 -t UTF-8 /data/csv/festival_std.csv | head -3
```

> 한글이 정상으로 보이면 성공

### 2) 적재 + 줄 수 1 차이 해결

```bash
# 축제 CSV 를 raw_festival_std 테이블로 적재한다
[root@dbserver1 ~]# /usr/local/bin/load_raw.sh /data/csv/festival_std.csv raw_festival_std
  > 칸 18개 / 파일 줄 수 1371 / 적재 건수 1372 / 경고 0
```

> 줄 수와 적재 건수가 1 차이 난다 → 원인을 찾는다

```bash
# 파일의 마지막 1바이트를 16진수로 본다
[root@dbserver1 ~]# tail -c 1 /data/csv/festival_std.csv | od -An -tx1
  > ba
```

> 0a(줄바꿈)가 아니다 = 마지막 줄 끝에 줄바꿈이 없다

> wc -l 은 줄바꿈 개수를 세므로 마지막 줄을 못 센다 (데이터는 1~1372번 모두 정상 적재)

```bash
# 스크립트를 고치기 전에 백업한다
[root@dbserver1 ~]# cp /usr/local/bin/load_raw.sh /usr/local/bin/load_raw.sh.bak
# 파일 끝에 줄바꿈이 없으면 하나 추가하는 줄을 스크립트에 끼워 넣는다
[root@dbserver1 ~]# sed -i '/^# 3) 첫 줄/i [ -n "$(tail -c 1 "$TMP")" ] && echo >> "$TMP"
# 파일 끝 줄바꿈 없으면 추가' /usr/local/bin/load_raw.sh
```

> 14-1 스크립트 전문에는 이미 반영되어 있다. 처음부터 따라 할 때는 백업 · sed 두 명령을 건너뛴다(두 번 실행하면 같은 줄이 2개 생긴다)

```bash
# 끼워 넣은 줄을 확인한다
[root@dbserver1 ~]# grep -n -B1 -A1 'tail -c 1' /usr/local/bin/load_raw.sh
# 앞에서 적재한 테이블과 적재 기록을 지운다
[root@dbserver1 ~]# mariadb tourdb -e "DROP TABLE raw_festival_std; DELETE FROM raw_load_logWHERE table_name='raw_festival_std';"
# 다시 적재한다
[root@dbserver1 ~]# /usr/local/bin/load_raw.sh /data/csv/festival_std.csv raw_festival_std
  > 파일 줄 수 1372 = 적재 건수 1372 / 경고 0
```

> 줄 수와 적재 건수가 같으면 성공

## 16. 관광지 원본 적재

### 1) CSV 옮기기 + 적재

```bash
# 자료: 전국관광지정보표준데이터 (data.go.kr 15021141) → 파일 다운로드에서 CSV 를 받는다
```

> 윈도우에서 이름을 spot_std.csv 로 바꾼다 (탐색기 보기 → 표시 → 파일 확장명을 켜고 확인)

```bash
# MobaXterm SFTP(프론트 서버)의 /tmp 에 올린 뒤 DB1 으로 복사한다
[root@dbserver1 ~]# scp root@10.10.56.100:/tmp/spot_std.csv /data/csv/spot_std.csv
# 파일 크기를 확인한다
[root@dbserver1 ~]# ls -l /data/csv/
  > 396,299 바이트
# 파일 인코딩을 확인한다
[root@dbserver1 ~]# file /data/csv/spot_std.csv
  > CSV ISO-8859 text
```

> EUC-KR 파일이다

```bash
# 줄 수를 센다
[root@dbserver1 ~]# wc -l /data/csv/spot_std.csv
  > 897
# UTF-8 로 변환해 앞 3줄을 본다
[root@dbserver1 ~]# iconv -f CP949 -t UTF-8 /data/csv/spot_std.csv | head -3
```

> 칸 22개, 한글이 정상이면 성공

```bash
# 15장 · 23쪽에서 고친 스크립트로 적재한다
[root@dbserver1 ~]# /usr/local/bin/load_raw.sh /data/csv/spot_std.csv raw_spot_std
  > 칸 22개 / 파일 줄 수 897 = 적재 건수 897 / 경고 0
```

## 17. 원본 데이터 점검 (정제 준비)

- 정제 규칙을 정하기 전에 원본(raw) 테이블의 날짜 · 빈 칸 · 좌표 · 중복 · 시도 이름을 조회로 점검합니다.
- 여러 줄 SQL 은 MariaDB 화면처럼 이어지는 줄을 -> 로 적었습니다.

### 1) 축제 날짜 점검

```bash
# 축제 시작일의 범위를 본다
MariaDB [tourdb]> SELECT MIN(축제시작일자), MAX(축제시작일자) FROM raw_festival_std;
  > 2013-08-31 ~ 2027-10-01
```

> 여러 해가 섞여 있다. 옛날 축제를 뺄 기준이 필요하다

```bash
# 날짜 형식이 YYYY-MM-DD 가 아닌 행을 센다
MariaDB [tourdb]> SELECT COUNT(*) FROM raw_festival_std
    -> WHERE 축제시작일자 NOT REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$';
  > 0
```

> 0건이면 형식은 깨끗하다

```bash
# 시작일이 종료일보다 늦은 행을 찾는다
MariaDB [tourdb]> SELECT raw_id, 축제명, 축제시작일자, 축제종료일자, 제공기관명
    -> FROM raw_festival_std WHERE 축제시작일자 > 축제종료일자;
  > 2건
  > 1282 계촌클래식축제 06-08 → 06-06
  > 1257 여수밤바다 불꽃축제 2025-10-25 → 2024-10-01
```

> 1282 는 시작 · 종료가 바뀐 것 → 교환한다

> 1257 은 원래 값을 알 수 없다 → 제외한다

> 정제 테이블에는 CHECK (시작일 <= 종료일) 제약으로 재발을 막는다

### 2) 빈 칸 · 좌표 점검

```bash
# 축제: 이름 · 주소 · 좌표가 빈 행을 센다
MariaDB [tourdb]> SELECT SUM(축제명 = '') AS 이름없음, SUM(소재지도로명주소 = '') AS 도로명없음,->        SUM(소재지지번주소 = '') AS 지번없음,
    ->        SUM(소재지도로명주소 = '' AND 소재지지번주소 = '') AS 주소둘다없음,
    ->        SUM(위도 = '' OR 경도 = '') AS 좌표없음
    -> FROM raw_festival_std;
  > 도로명 없음 217 / 지번 없음 254 / 둘 다 없음 0 / 좌표 없음 231 (약 17%)
```

> 주소는 둘 중 하나가 항상 있다 = 모든 축제의 지역을 알 수 있다

```bash
# 관광지: 구분별 건수를 본다
MariaDB [tourdb]> SELECT 관광지구분, COUNT(*) FROM raw_spot_std GROUP BY 관광지구분;
  > 관광지 877 / 관광단지 20
# 관광지: 좌표 · 소개 · 수용인원이 빈 행을 센다
MariaDB [tourdb]> SELECT SUM(위도 = '' OR 경도 = '') AS 좌표없음, SUM(관광지소개 = '') AS 소개없음,->        SUM(수용인원수 = '') AS 수용인원없음
    -> FROM raw_spot_std;
  > 빈 칸 0
# 축제: 좌표가 범위(위도 33~39, 경도 124~132)를 벗어난 행을 센다
MariaDB [tourdb]> SELECT COUNT(*) FROM raw_festival_std
    -> WHERE 위도 <> '' AND (위도+0 NOT BETWEEN 33 AND 39 OR 경도+0 NOT BETWEEN 124 AND 132);
  > 0
# 관광지: 좌표가 범위를 벗어난 행을 센다
MariaDB [tourdb]> SELECT COUNT(*) FROM raw_spot_std
    -> WHERE 위도+0 NOT BETWEEN 33 AND 39 OR 경도+0 NOT BETWEEN 124 AND 132;
  > 0
```

### 3) 축제 중복 점검

```bash
# 이름과 시작일이 같은 축제 묶음을 찾는다
MariaDB [tourdb]> SELECT 축제명, 축제시작일자, COUNT(*) AS cnt FROM raw_festival_std
    -> GROUP BY 축제명, 축제시작일자 HAVING cnt > 1 ORDER BY cnt DESC LIMIT 10;
```

> 같은 이름 + 같은 시작일 = 중복으로 본다 (장소는 글자가 달라서 기준에서 뺀다)

```bash
# 중복된 축제를 누가 등록했는지 본다
MariaDB [tourdb]> SELECT raw_id, 축제명, 축제시작일자, 축제종료일자, 개최장소, 제공기관명
    -> FROM raw_festival_std
    -> WHERE 축제명 IN ('보성다향대축제', '울산옹기축제', '울산쇠부리축제')
    -> ORDER BY 축제명, raw_id;
```

> 원인: 같은 축제를 한국관광공사 / 시 · 도 / 시 · 군 · 구가 각각 등록했다

> 보성 2025(242번)는 작년 행사라 중복이 아니다 (시작일까지 묶어서 구분된다)

```bash
# 중복 묶음 수와 지워질 행 수를 센다
MariaDB [tourdb]> SELECT COUNT(*) AS 중복그룹수, SUM(cnt - 1) AS 지워질행수
    -> FROM (SELECT COUNT(*) cnt FROM raw_festival_std
    ->       GROUP BY 축제명, 축제시작일자 HAVING cnt > 1) t;
  > 중복 그룹 45개 / 지워질 행 48건
```

> 1,372 → 1,324

### 4) 시도 이름 점검

```bash
# 축제: 주소 첫 단어(시도)별 건수를 본다
MariaDB [tourdb]> SELECT SUBSTRING_INDEX(IF(소재지도로명주소<>'', 소재지도로명주소, 소재지지번주소), ' ', 1) AS 시도,->        COUNT(*)
    -> FROM raw_festival_std GROUP BY 시도 ORDER BY 2 DESC;
  > 21종류로 섞여 있다
  > 서울특별시 192 / 서울시 3, 충청남도 119 / 충남 1
  > 전라남도 60 / 광주광역시 7 / 전남광주통합특별시 104, 울릉군 3 (시도 빠짐)
# 관광지: 주소 첫 단어(시도)별 건수를 본다
MariaDB [tourdb]> SELECT SUBSTRING_INDEX(IF(소재지도로명주소<>'', 소재지도로명주소, 소재지지번주소), ' ', 1) AS 시도,->        COUNT(*)
    -> FROM raw_spot_std GROUP BY 시도 ORDER BY 2 DESC;
  > 17종류, 전남광주통합특별시 149 / 전라남도 95 / 광주광역시 1 이 섞여 있다
```

> 이름을 통일하는 대응표가 필요하다 → 19장 · 27쪽 map_sido_name 으로 해결한다

### 5) 관광지 숫자 칸 · 중복 점검

```bash
# 면적 · 수용인원 · 주차 · 지정일자의 형식이 이상한 행을 센다
MariaDB [tourdb]> SELECT SUM(면적 NOT REGEXP '^[0-9]+(\\.[0-9]+)?$') AS 면적_숫자아님,
    ->        SUM(수용인원수 NOT REGEXP '^[0-9]+$') AS 수용인원_숫자아님,
    ->        SUM(주차가능수 NOT REGEXP '^[0-9]+$') AS 주차_숫자아님,
    ->        SUM(지정일자 NOT REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$') AS 지정일자_형식이상
    -> FROM raw_spot_std;
  > 형식 이상 0
```

> 0 이면 깨끗하다

```bash
# 이름과 지번주소가 같은 관광지를 찾는다
MariaDB [tourdb]> SELECT raw_id, 관광지명, 소재지지번주소, 제공기관명, 데이터기준일자
    -> FROM raw_spot_std
    -> WHERE (관광지명, 소재지지번주소) IN (
    ->   SELECT 관광지명, 소재지지번주소 FROM raw_spot_std
    ->   GROUP BY 관광지명, 소재지지번주소 HAVING COUNT(*) > 1)
    -> ORDER BY 관광지명, raw_id;
  > 11그룹 11건
```

> 원인: 같은 기관이 옛날 자료(2020 · 2021)와 새 자료(2024 · 2026)를 둘 다 등록했다 (칠곡군 10곳,대전 뿌리공원 1곳)

> 규칙 초안: 데이터기준일자가 최신인 1건만 남긴다 → 897 → 886

> 주의: 지번주소가 빈 칸끼리도 같다고 묶인다 → 정제 때는 이름 + (도로명 또는 지번)으로 묶는다

> 참고: 원본은 TEXT 칸이라 인덱스가 없어 1.8초 걸린다 → 정제 테이블에서 개선한다

## 18. 법정동 코드표 적재

### 1) CSV 옮기기 + 적재

```bash
# 자료: 국토교통부_전국 법정동 (data.go.kr 15063424) → CSV 를 받는다
```

> 용도: 주소 → 지역코드 변환 기준표, 시도 이름 통일 근거

```bash
# 프론트 서버의 파일을 DB1 으로 복사한다
[root@dbserver1 ~]# scp root@10.10.56.100:/tmp/bjd_code.csv /data/csv/bjd_code.csv
# 파일 인코딩을 확인한다
[root@dbserver1 ~]# file /data/csv/bjd_code.csv
  > CSV Unicode text, UTF-8 (with BOM)
```

> 앞의 두 파일(EUC-KR)과 다르다

```bash
# 줄 수를 센다
[root@dbserver1 ~]# wc -l /data/csv/bjd_code.csv
  > 20561
# (주의 확인) UTF-8 파일을 EUC-KR 로 보고 변환하면 에러가 난다
[root@dbserver1 ~]# iconv -f CP949 -t UTF-8 /data/csv/bjd_code.csv | head -3
  > iconv: illegal input sequence
# UTF-8 파일은 변환 없이 바로 본다
[root@dbserver1 ~]# head -3 /data/csv/bjd_code.csv
```

> file 결과가 ISO-8859 면 iconv 를 쓰고, UTF-8 이면 head 만 쓴다

```bash
# 법정동 코드표를 raw_bjd_code 테이블로 적재한다
[root@dbserver1 ~]# /usr/local/bin/load_raw.sh /data/csv/bjd_code.csv raw_bjd_code
  > utf-8 / 칸 7개 / 20561 = 20561 / 경고 0
```

> 스크립트가 UTF-8 은 변환 없이 넣고, BOM 은 자동으로 지운다

```bash
# BOM 이 지워졌는지 첫 칸 이름으로 조회해 확인한다
[root@dbserver1 ~]# mariadb tourdb -e "SELECT 법정동코드, 시도명, 시군구명 FROM raw_bjd_code LIMIT 3;"
```

> 조회가 되면 성공 (BOM 이 남으면 칸을 못 찾는다)

### 2) 공식 시도 목록 확인

```bash
# 시군구 · 읍면동이 빈 행(= 시도 자체)만 뽑아 공식 시도 목록을 본다
MariaDB [tourdb]> SELECT LEFT(법정동코드, 2) AS 시도코드, 시도명, 생성일자
    -> FROM raw_bjd_code
    -> WHERE 시군구명 = '' AND 읍면동명 = ''
    -> ORDER BY 시도코드;
  > 공식 시도 16개
  > 전남광주통합특별시 = 12 (2026-06-30 생성), 광주(29) · 전남(46)은 목록에 없다
  > 강원특별자치도 51 (2023), 전북특별자치도 52 (2024)
```

> 원본의 전라남도 / 광주광역시는 통합 전 옛 이름이다

> 법정동 기준이면 축제 21종류 · 관광지 17종류를 16개로 통일할 수 있다

## 19. 시도 이름 대응표

### 1) 대응표 생성 + 검증

```bash
# 원본 시도 이름을 공식 16개로 통일하는 대응표를 만든다
MariaDB [tourdb]> CREATE TABLE map_sido_name (
    ->   raw_name VARCHAR(30) PRIMARY KEY COMMENT '원본에 적힌 이름',
    ->   std_name VARCHAR(30) NOT NULL    COMMENT '표준 이름 (법정동 코드표 기준)'
    -> ) COMMENT='시도 이름 통일 대응표';
```

> 이름만 통일하므로 코드 체계(법정동 / TourAPI)가 정해져도 그대로 쓸 수 있다

```bash
# 공식 이름 16개를 법정동 코드표에서 그대로 가져와 넣는다
MariaDB [tourdb]> INSERT INTO map_sido_name (raw_name, std_name)
    -> SELECT 시도명, 시도명 FROM raw_bjd_code
    -> WHERE 시군구명 = '' AND 읍면동명 = '';
# 다르게 적힌 이름 5개를 넣는다
MariaDB [tourdb]> INSERT INTO map_sido_name (raw_name, std_name) VALUES
    ->   ('서울시',       '서울특별시'),
    ->   ('충남',         '충청남도'),
    ->   ('전라남도',      '전남광주통합특별시'),
    ->   ('광주광역시', '전남광주통합특별시'),
    ->   ('울릉군',       '경상북도');
```

> 전라남도 · 광주광역시는 2026-06-30 통합 전 옛 이름이다

> 울릉군은 시도가 빠지고 군 이름부터 적힌 주소다

```bash
# 검증 1: 원본 이름 중 대응표에 없는 것을 찾는다
MariaDB [tourdb]> SELECT DISTINCT SUBSTRING_INDEX(IF(소재지도로명주소<>'', 소재지도로명주소, 소재지지번주소), ' ', 1)-> FROM raw_festival_std-> WHERE SUBSTRING_INDEX(IF(소재지도로명주소<>'', 소재지도로명주소, 소재지지번주소), ' ', 1)->       NOT IN (SELECT raw_name FROM map_sido_name);
  > Empty set
```

> 축제 · 관광지 모두 Empty set 이면 성공

```bash
# 검증 2: 통일한 뒤 축제 시도별 건수를 본다
MariaDB [tourdb]> SELECT m.std_name, COUNT(*) AS 축제수
    -> FROM raw_festival_std f
    -> JOIN map_sido_name m
    ->   ON m.raw_name = SUBSTRING_INDEX(IF(f.소재지도로명주소<>'', f.소재지도로명주소, f.소재
지지번주소), ' ', 1)
    -> GROUP BY m.std_name ORDER BY 축제수 DESC;
  > 16개, 합계 1,372
  > 서울 195 = 192 + 서울시 3 / 전남광주 171 = 104 + 전남 60 + 광주 7
  > 충남 120 = 119 + 충남 1 / 경북 97 = 94 + 울릉군 3
```

> 합계가 1,372 면 빠진 행이 없다

## 20. 입장객 · 개최계획 원본 적재

### 1) CSV 옮기기 + 입장객 16개 적재

```bash
# 자료: 주요관광지점 입장객 CSV 16개(시도별, 2024-01~2026-06) + 문체부 지역축제 개최계획 2024 · 2025 · 2026
# 프론트 서버에 업로드 폴더를 만든다
[root@dbserver1 ~]# ssh root@10.10.56.100 mkdir -p /tmp/up
```

> 만든 뒤 MobaXterm SFTP 로 /tmp/up 에 파일을 올린다

```bash
# 예전 입장객 파일을 치울 폴더를 만든다
[root@dbserver1 ~]# mkdir -p /data/csv/old_visitors
# 예전 입장객 파일을 old_visitors 로 옮긴다
[root@dbserver1 ~]# mv /data/csv/place_visitors/*.csv /data/csv/old_visitors/ 2>/dev/null
# 입장객 CSV 를 DB1 으로 복사한다
[root@dbserver1 ~]# scp 'root@10.10.56.100:/tmp/up/*.csv' /data/csv/place_visitors/
# 정제 SQL 파일을 복사한다
[root@dbserver1 ~]# scp 'root@10.10.56.100:/tmp/up/tourdb_clean.sql' /root/
# 여러 파일 적재 스크립트를 복사한다
[root@dbserver1 ~]# scp 'root@10.10.56.100:/tmp/up/load_raw_multi.sh' /usr/local/bin/
# 스크립트를 root 만 실행하게 한다
[root@dbserver1 ~]# chmod 700 /usr/local/bin/load_raw_multi.sh
# 복사된 입장객 파일 수를 센다
[root@dbserver1 ~]# ls /data/csv/place_visitors | wc -l
  > 16
# 여러 CSV 를 한 테이블로 적재한다
[root@dbserver1 ~]# load_raw_multi.sh raw_place_visitors 2 /data/csv/place_visitors/*.csv
  > 16개 파일 모두 [완료] / 합계 5,928행 / 칸 39 / 경고 0
```

> 쓰는 법: load_raw_multi.sh <테이블> <머리글 줄 수> <파일들>

```bash
# 파일별 적재 기록을 본다
[root@dbserver1 ~]# mariadb -t tourdb -e "SELECT file_name, col_cnt, file_lines, loaded_rows, warnings FROM raw_load_log WHERE table_name='raw_place_visitors';"
```

### 2) 개최계획 적재 (머리글 줄 수 수정 후 재적재)

- 처음에는 계획서대로 머리글 2 · 3 · 3줄로 적재해서 머리글 일부가 데이터 행으로 들어갔습니다.
- 실제 파일의 머리글은 2024 = 5줄, 2025 · 2026 = 6줄이었습니다.
- raw 테이블을 지우고 머리글 줄 수를 고쳐 다시 적재했습니다(raw 만 다시 넣으면 됩니다).

```bash
# 2024 개최계획을 머리글 5줄로 적재한다
[root@dbserver1 ~]# load_raw_multi.sh raw_festival_plan_2024 5 /data/csv/festival_plan/*2024*.csv
  > 1,171행 / 경고 0
# 2025 개최계획을 머리글 6줄로 적재한다
[root@dbserver1 ~]# load_raw_multi.sh raw_festival_plan_2025 6 /data/csv/festival_plan/*2025*.csv
  > 1,215행 / 경고 0
# 2026 개최계획을 머리글 6줄로 적재한다
[root@dbserver1 ~]# load_raw_multi.sh raw_festival_plan_2026 6 /data/csv/festival_plan/*2026*.csv
  > 1,268행 / 경고 0
```

> 머리글 찌꺼기 1 · 1 · 2행이 들어 있다. 축제명이 빈 행이라 정제 때 자동으로 빠진다

## 21. 정제 실행 (raw → 정제 테이블 4개)

### 1) 정제 SQL 실행 + 에러 해결

```bash
# 정제 SQL 을 한 번에 실행하고 결과를 파일로도 저장한다
[root@dbserver1 ~]# mariadb -t tourdb < /root/tourdb_clean.sql 2>&1 | tee /data/csv/.work/clean_result.txt
```

> -t 는 결과를 표 모양으로 낸다. tee 는 결과를 파일로도 저장한다 (발표 근거)

```bash
# 결과 파일에 에러가 있는지 찾는다
[root@dbserver1 ~]# grep -n "ERROR" /data/csv/.work/clean_result.txt
```

> 아무것도 안 나오면 성공

- 트러블슈팅 — 첫 실행에서 ERROR 1270 Illegal mix of collations 가 났습니다.
- 원인: 함수 안 글자와 테이블 칸의 문자 비교 규칙(collation)이 달랐습니다.
- 조치: SQL 맨 위에 접속 규칙을 tourdb 기본값으로 맞추는 줄을 추가했습니다.
- 확인: 다시 실행해 위 grep 에서 아무것도 안 나오면 됩니다.

```bash
# /root/tourdb_clean.sql 맨 위에 추가한 줄
  > SET collation_connection = (SELECT DEFAULT_COLLATION_NAME FROM information_schema.SCHEMATA WHERE SCHEMA_NAME='tourdb');
```

- 정제 내용 요약:
- 공통 함수: 빈칸 → NULL, '1,052,382' → 숫자, 날짜 통일, 시도 정식 이름(sido_map)
- 관광지 897 → 860 (옛/새 행정구역 이름 중복 37건 → 기준일 최신만)
- 축제 종료일 2024 이후 1,209 → 취소 3 · 관광공사 겹침 48 제거
- 입장객 가로 30개월 → 월별 1행으로 펼침 (내국인/외국인/합계 3행 → 1행)
- 개최계획 연도별 양식 → 한 테이블, 유형 75종 → 5종
- 모든 정제 행에 src_raw_id(원본 행 번호) → 추적 가능

### 2) 확인 결과

```bash
# 저장한 결과 파일을 본다 (q 로 나간다)
[root@dbserver1 ~]# less /data/csv/.work/clean_result.txt
  > 3-4 열 위치 검증 : 0 / 0 / 0 (연 합계 = 월 합)
  > 3-5 입장객 : 59,441행 / 2,427곳 / 30개월 / content_id 0
  > 3-6 구분 집계 : 구분없음 1,353 + 내·외 구분 1,074 = 2,427
  > 3-7 합계≠내+외 0 / 0명 칸 2,819 / 외국인 빈칸 510 (기록용)
  > 3-8 원본 대조 : 부산시립박물관 2024-01 = 11,626 (내 10,841 + 외 785) → 원본과 같음
  > 4-1 개최계획 원본 1,171 / 1,215 / 1,268 → 정제 3,649
  > 최종 : places 860 / festivals 1,158 / place_visitors 59,441 / festival_visitors 3,649
```

> festivals 1,158 은 22장 · 30쪽에서 1,135 가 된다

> 화면에서 한글 표가 어긋나 보이는 것은 MobaXterm 글꼴 폭 문제다 (데이터는 정상)

## 22. 축제 중복 추가 제거

### 1) 중복 발견

- 정제 SQL 의 확인 쿼리에 축제 중복 검사가 빠져 있어 따로 검사했습니다.

```bash
# 이름(회차 뗀 것)과 시작일이 같은 축제 묶음을 찾는다
MariaDB [tourdb]> SELECT f_strip_round(name) n, start_date, COUNT(*) c FROM festivals GROUPBY n, start_date HAVING c > 1;
  > 23묶음이 남아 있다
```

> 원인: 지자체끼리 중복 등록 (전라남도 + 전남광주통합특별시, 시 + 구 · 군)

> 정제 규칙은 「관광공사 vs 지자체」 겹침만 지웠다

### 2) 미리 보기 + 삭제

```bash
# 지울 행을 fest_dup_del 표에 먼저 모은다 (삭제 근거로 보관)
MariaDB [tourdb]> CREATE TABLE fest_dup_del AS
    -> SELECT f.festival_id, f.name, f.sido, f.sigungu, f.start_date, r.`제공기관명` prov, r.`데이터기준일자` bdate-> FROM (SELECT f.festival_id, ROW_NUMBER() OVER (PARTITION BY f_strip_round(f.name), f.start_date, COALESCE(f.sigungu,'')->         ORDER BY (f.lat IS NULL), r.`데이터기준일자` DESC, f.festival_id DESC) rn
    ->       FROM festivals f JOIN raw_festival_std r ON r.raw_id = f.src_raw_id) x
    -> JOIN festivals f ON f.festival_id = x.festival_id
    -> JOIN raw_festival_std r ON r.raw_id = f.src_raw_id
    -> WHERE x.rn > 1;
```

> 기준: 이름(회차 뗀 것) + 시작일 + 시군구가 같으면 1건만 남긴다

> 남길 행: 좌표 있는 행 → 데이터기준일자 최신

> 시군구가 다르면 남긴다 (명량대첩축제처럼 두 지역 공동 개최)

```bash
# 지울 행 수를 센다
MariaDB [tourdb]> SELECT COUNT(*) AS del_cnt FROM fest_dup_del;
  > 23
# 모아 둔 행을 festivals 에서 지운다
MariaDB [tourdb]> DELETE FROM festivals WHERE festival_id IN (SELECT festival_id FROM fest_dup_del);
# 남은 축제 수를 센다
MariaDB [tourdb]> SELECT COUNT(*) FROM festivals;
  > 1,135
# 같은 기준으로 중복이 남았는지 다시 찾는다
MariaDB [tourdb]> SELECT f_strip_round(name) n, start_date, sigungu, COUNT(*) c FROM festivals GROUP BY n, start_date, sigungu HAVING c > 1;
  > Empty set
```

> Empty set 이면 성공

### 3) 정제 SQL 에 반영

```bash
# 정제를 다시 돌려도 중복이 안 살아나게 /root/tourdb_clean.sql 맨 끝에 같은 규칙을 덧붙인다
[root@dbserver1 ~]# cat >> /root/tourdb_clean.sql <<'EOF'
  > -- 2-3. 축제 : 지자체끼리 중복 등록 제거 (위 22-2 SQL 동일 + [확인 2-6])
  > EOF
```

> 실제로는 2) 의 SQL 과 확인 쿼리가 들어간다

> >> 는 덧붙이기다 (> 하나면 원래 내용이 지워진다)

> <<'EOF' 는 사이 글자를 그대로 넣는다 (백틱도 그대로)

```bash
# 덧붙인 끝 3줄을 확인한다
[root@dbserver1 ~]# tail -3 /root/tourdb_clean.sql
# (참고) 정제 SQL 파일 위치를 찾는다
[root@dbserver1 ~]# find / -name 'tourdb_clean*.sql' 2>/dev/null
```

## 23. ERD 정규화 + FK

### 1) ERD SQL (/root/tourdb_erd.sql)

- 원칙은 세 가지입니다.
- 이유 있는 것만 분리합니다.
- 기존 칸은 지우지 않습니다(백엔드 쿼리 보호).
- 다시 실행해도 됩니다.
- 전체 SQL 은 프로젝트 claude/tourdb_erd.sql 입니다.

```bash
# /root/tourdb_erd.sql — ① regions(지역) 테이블
  > CREATE TABLE regions (
  >   region_id INT AUTO_INCREMENT PRIMARY KEY,
  >   sido VARCHAR(50) NOT NULL, sigungu VARCHAR(50) NULL,
  >   sigungu_k VARCHAR(50) AS (COALESCE(sigungu,'')) PERSISTENT,
  >   bjd_code CHAR(5) NULL,
  >   UNIQUE KEY uk_region (sido, sigungu_k), UNIQUE KEY uk_bjd (bjd_code));
```

> 4개 테이블에 반복되는 (시도, 시군구)를 한 곳에 모은다. bjd_code = 법정동 5자리

> sigungu_k 는 NULL 이 UNIQUE 검사가 안 돼서 둔 칸이다

- 나머지 단계:
- ① 이어서: 4개 테이블에 region_id 추가 → 값 채우기 → FK (fk_places_region 등 4개)
- ② place_visitors.place_id → places (이름 + 시군구로 연결, NULL 허용) — FK fk_pv_place
- ③ place_facilities(시설): '주차장+화장실' 처럼 한 칸에 여러 값 → 한 행 한 값 (제1정규형).JSON_TABLE 로 '+' 기준으로 나눕니다. FK fk_pf_place (관광지를 지우면 시설도 삭제)
- FK 를 걸지 않은 것: content_id (DB2 는 다른 서버) / 개최계획 ↔ 축제 (이름 표기가 달라 확실한 키없음)

### 2) 실행 + 검증

```bash
# ERD SQL 을 실행하고 결과를 파일로도 저장한다
[root@dbserver1 ~]# mariadb -t tourdb < /root/tourdb_erd.sql 2>&1 | tee /data/csv/.work/erd_result.txt
  > no_region 4개 테이블 모두 0 / 입장객↔관광지 연결 157곳
  > 시설 편익 849곳 · 볼거리 358 · 즐길거리 204 · 숙박 182 · 편의 179
  > FK 6개 (fk_festivals_region, fk_fv_region, fk_places_region, fk_pf_place, fk_pv_place, fk_pv_region)
```

> no_region 이 모두 0 이고 FK 가 6개면 성공

> 연결이 157곳뿐인 이유: 관광지 표준데이터와 입장객 통계는 다른 기관 자료라 이름 표기가 다르다

## 24. 지역 이름 · 법정동 코드 정리

### 1) 전남 · 광주 통일

- 전라남도 · 광주광역시를 전남광주통합특별시(2026-06-30 통합, 법정동 코드 12)로 통일합니다.
- 같은 지역이 테이블마다 다른 이름이라 연결이 끊겼기 때문입니다.
- 최신 데이터 · DB2 · 백엔드(map_sido_name)가 새 이름을 씁니다.
- 광주/전남 구분은 시군구 칸으로 할 수 있습니다.

```bash
# 시도 대응표(sido_map)에 옛 이름 4개를 새 이름으로 넣는다
MariaDB [tourdb]> INSERT INTO sido_map VALUES ('전라남도','전남광주통합특별시'),('광주광역
시','전남광주통합특별시'),('전남','전남광주통합특별시'),('광주','전남광주통합특별시')
    ->   ON DUPLICATE KEY UPDATE std_name = VALUES(std_name);
# 관광지의 시도 이름을 바꾼다
MariaDB [tourdb]> UPDATE places            SET sido='전남광주통합특별시' WHERE sido IN ('전라
남도','광주광역시');
# 축제의 시도 이름을 바꾼다
MariaDB [tourdb]> UPDATE festivals         SET sido='전남광주통합특별시' WHERE sido IN ('전라
남도','광주광역시');
# 입장객의 시도 이름을 바꾼다
MariaDB [tourdb]> UPDATE place_visitors    SET sido='전남광주통합특별시' WHERE sido IN ('전라
남도','광주광역시');
# 개최계획의 시도 이름을 바꾼다
MariaDB [tourdb]> UPDATE festival_visitors SET sido='전남광주통합특별시' WHERE sido IN ('전라남도','광주광역시');
```

### 2) 시군구 표기 정리 (/root/fix_sigungu.sql)

- 법정동 코드표와 이름이 달라 코드를 못 찾은 25개를 정리합니다.
- 4개 테이블에 같은 식을 씁니다.
- '-'(광역 축제) → NULL / ○○특례시 → ○○시 / 세종 → NULL
- '동구,중구' → 동구 / '서초구남부순환로317길' → 서초구 / '중구 (인천관광공사)' → 중구
- '심원면' → 고창군 / '본청, 영동군' → 영동군
- 인천 2026 개편: 동구 → 제물포구 / 중구 → 영종구(영종 · 운서 · 을왕 등) 또는 제물포구 / 서구 →검단구(검단 · 마전 · 당하 등) 또는 서해구 (주소가 없으면 이름으로 판단)

```bash
# /root/fix_sigungu.sql
  > UPDATE places SET sigungu = CASE
  >   WHEN sido LIKE '세종%' THEN NULL
  >   WHEN sigungu IN ('-','') THEN NULL
  >   WHEN sigungu LIKE '%특례시' THEN REPLACE(sigungu,'특례시','시')
  >   ... (위 규칙)
  >   ELSE sigungu END WHERE ...;
# 시군구 표기 정리 SQL 을 실행한다
[root@dbserver1 ~]# mariadb tourdb < /root/fix_sigungu.sql
```

### 3) 법정동 코드 채우기 (/root/fill_bjd.sql)

```bash
# /root/fill_bjd.sql — regions.bjd_code 를 법정동 코드표에서 채운다
  > UPDATE regions r
  > JOIN (SELECT TRIM(`시도명`) sd, COALESCE(TRIM(`시군구명`),'') sg, LEFT(`법정동코드`,5) code,
  >              ROW_NUMBER() OVER (PARTITION BY TRIM(`시도명`), COALESCE(TRIM(`시군구명
  `),'') ORDER BY `생성일자` DESC, `법정동코드` DESC) rn
  >       FROM raw_bjd_code
  >       WHERE COALESCE(TRIM(`읍면동명`),'')='' AND COALESCE(TRIM(`리명`),'')='' AND RIGHT(`
  법정동코드`,5)='00000') b
  >   ON b.sd = r.sido AND b.sg = r.sigungu_k AND b.rn = 1
  > SET r.bjd_code = b.code;
  > UPDATE regions SET bjd_code='36110' WHERE sido LIKE '세종%';
```

> 법정동 코드표에서 시도명 + 시군구명이 같은 「시군구 단위 행」(읍면동 빈칸, 끝 00000)의 앞 5자리를가져온다

> 세종은 36110 으로 따로 넣는다

```bash
# 표기 정리 → ERD 다시 실행(regions 재생성) → 코드 채우기 순서로 실행한다
[root@dbserver1 ~]# mariadb tourdb < /root/fix_sigungu.sql && mariadb -t tourdb < /root/tourdb_erd.sql > /data/csv/.work/erd_result4.txt 2>&1 && mariadb -t tourdb < /root/fill_bjd.sql
  > regions 240개 / no_code 0 / 전남광주 새 코드(12xxx) 28 / 옛 코드 46·29 = 0
```

> no_code 가 0 이고 옛 코드가 0 이면 성공

## 25. Backend 맞춤 열 추가 (A안, DB2 통합 조회용)

### 1) 백업 + 규칙 확인

```bash
# 백업 폴더를 만든다
[root@dbserver1 ~]# mkdir -p /root/backup/db1
# 바꿀 테이블 5개를 백업한다
[root@dbserver1 ~]# mariadb-dump --single-transaction tourdb places festivals place_visitorsfestival_visitors regions > /root/backup/db1/tourdb_before_A_20261110.sql
  > 12MB
# 백업 파일 안의 CREATE TABLE 개수를 센다
[root@dbserver1 ~]# grep -c '^CREATE TABLE' /root/backup/db1/tourdb_before_A_20261110.sql
  > 5
```

> 5 면 성공

> 되돌리기: mariadb tourdb < /root/backup/db1/tourdb_before_A_20261110.sql

```bash
# name_key 규칙을 확인한다
  > 군산세관본관 / 방호정감입곡류천 / 월아산숲속의진주 / 남산&N서울타워 / NULL
```

> name_key 는 DB2 와 글자 하나까지 같아야 한다. 기대값과 일치하면 성공

### 2) 열 · 코드 · name_key · 인덱스 추가 (/root/db1_A.sql)

- 4개 테이블에 열 3개를 더합니다 — name_key(비교용 이름) / sido_code(시도 2자리, 세종 36110) /sigungu_code(시군구 5자리).

```bash
# /root/db1_A.sql
  > ALTER TABLE places ADD COLUMN name_key VARCHAR(255) NULL AFTER name,
  >   ADD COLUMN sido_code VARCHAR(5) NULL AFTER sigungu, ADD COLUMN sigungu_code CHAR(5) NU
  LL AFTER sido_code;
  > UPDATE places t JOIN regions r ON r.region_id = t.region_id
  >     SET t.sido_code = CASE WHEN r.bjd_code LIKE '36%' THEN '36110' ELSE LEFT(r.bjd_code,
  2) END,
  >         t.sigungu_code = CASE WHEN r.bjd_code LIKE '36%' THEN '36110' WHEN RIGHT(r.bjd_co
  de,3)='000' THEN NULL ELSE r.bjd_code END;
  > UPDATE places SET name_key = NULLIF(REPLACE(REGEXP_REPLACE(REGEXP_REPLACE(TRIM(name),'^(*[([][^])]*[])])*',''),'[([].*$',''),' ',''),'');
```

> 코드는 regions.bjd_code 를 복사한다 (반정규화 = 조회 속도용 복사본)

> name_key: 앞 괄호 묶음은 건너뛴다 → 첫 ( 또는 [ 부터 버린다 → 공백을 없앤다

> 인덱스: idx_code(sido_code, sigungu_code) / idx_sigungu_key / idx_sigungu_date / idx_key_ym / idx_key_plan

> FULLTEXT ft_description (places, festivals 소개 글 단어 검색)

```bash
# 열 추가 SQL 을 실행하고 결과를 파일로도 저장한다
[root@dbserver1 ~]# mariadb -t tourdb < /root/db1_A.sql 2>&1 | tee /data/csv/.work/db1_A_result.txt
```

### 3) 검증 결과

```bash
# 실행 결과에서 확인한 값
  > no_sido 4개 모두 0 / no_key 0 / no_sgg 는 festival_visitors 290
  > DB2와 같은 코드 : 종로 11/11110, 신안 12/12870, 세종 36110/36110, 의왕 41/41430, 음성 43/43770
  > name_diff 0 / 인덱스 8개(FULLTEXT 2개) 생성
```

> no_sgg 290 은 광역 축제라 정상이다

> 같은 시군구 · 같은 name_key 인 관광지는 고치지 않고 백엔드에 전달했다: 문경철로자전거 3곳, 춘천호반 2곳

### 4) 일반구 12곳 구 코드로 수정 (백엔드 요청 6-8)

- 수원 · 성남 · 안양 · 부천 · 안산 · 고양 · 용인 · 청주 · 천안 · 포항 · 창원 · 전주는 시 코드를구 코드로 바꿉니다(예: 성남 41130 → 분당구 41135).
- SQL 은 백엔드가 만든 /root/db1_gu_fix.sql 입니다.

```bash
# 백엔드가 만든 SQL 에 위험한 명령이 있는지 먼저 찾는다
[root@dbserver1 ~]# grep -n -i -E 'DROP|DELETE|TRUNCATE' /root/db1_gu_fix.sql
  > tmp_gu_map 2줄만
```

> 임시 대응표 tmp_gu_map 만 만들고 지운다 = 위험한 명령 없음

```bash
# 바꿀 테이블 4개를 백업한다
[root@dbserver1 ~]# mariadb-dump --single-transaction tourdb places festivals place_visitorsfestival_visitors > /root/backup/db1/tourdb_before_gu_20261110.sql
# 일반구 코드 수정 SQL 을 실행한다
[root@dbserver1 ~]# mariadb tourdb --table < /root/db1_gu_fix.sql
  > 구 단위로 바뀐 행 places 16 + festivals 128 = 144 / place_visitors 108
```

> 144 는 백엔드 예상과 같다

> sigungu 는 '성남시 분당구' 형식이 된다. name_diff 가 이만큼 0 이 아니게 되는 것은 정상이다

## 26. 트러블슈팅 : 화면 검색 0건

### 1) 원인 찾기

- 증상은 프론트에서 어느 지역 · 날짜로 검색해도 결과가 0건인 것입니다.

```bash
# DB1 에서 같은 조건으로 직접 조회한다
MariaDB [tourdb]> SELECT name, sido, sigungu, start_date, end_date FROM festivals
    -> WHERE start_date <= '2026-11-13' AND end_date >= '2026-11-11';
  > 광주 관광지 15곳, 축제 3건이 나온다
```

> 직접 조회하면 나온다 = 정제 데이터는 정상

- 원인 1: 백엔드 main.py 에서 search · places 라우터가 「정제 후」로 주석 처리(꺼짐)되어 있었습니다.
- 원인 2: 백엔드와 약속한 열(sido_code, sigungu_code, name_key)이 DB1 에 없었습니다. → 조치: 25장 · 32쪽에서 추가
- 원인 3: 전남 · 광주 이름이 DB2 · 백엔드와 달랐습니다. → 조치: 24장 · 31쪽에서 통일

### 2) 다시 정제할 때 실행 순서 (중요)

- 정제를 처음부터 다시 돌리면 아래 순서대로 모두 다시 실행해야 같은 상태가 됩니다.

```bash
# 1) 정제 + 축제 중복 제거
[root@dbserver1 ~]# mariadb -t tourdb < /root/tourdb_clean.sql
# 2) 전남 · 광주 통일
```

> 24장 1) · 31쪽 의 INSERT 1개 + UPDATE 4개를 실행한다

```bash
# 3) 시군구 표기 정리
[root@dbserver1 ~]# mariadb tourdb < /root/fix_sigungu.sql
# 4) regions · 시설 · FK
[root@dbserver1 ~]# mariadb -t tourdb < /root/tourdb_erd.sql
# 5) 법정동 코드
[root@dbserver1 ~]# mariadb -t tourdb < /root/fill_bjd.sql
```

> ERD 만 다시 돌려도 regions 코드가 비므로 5) 를 바로 이어서 실행한다

```bash
# 6) 열 추가 · 코드 · name_key · 인덱스
[root@dbserver1 ~]# mariadb -t tourdb < /root/db1_A.sql
# 7) 일반구 코드
[root@dbserver1 ~]# mariadb tourdb --table < /root/db1_gu_fix.sql
# 8) 운영정보: 수용인원 칸
[root@dbserver1 ~]# mariadb -t < /root/add_ops.sql
```

## 27. 트러블슈팅 : 세종 검색 0건 (DB1 문제 아님 확인)

### 1) DB1 데이터 확인

- 증상은 프론트에서 세종특별자치시 · 2026-10-09~10-24 로 검색하면 0건인 것입니다(화면 주소region=36).

```bash
# 테이블 행 수와 새 열이 채워졌는지 확인한다
MariaDB [tourdb]> SELECT 'places' t, COUNT(*) cnt, COUNT(sido_code) code_ok, COUNT(name_key)key_ok FROM places-> UNION ALL SELECT 'festivals', COUNT(*), COUNT(sido_code), COUNT(name_key) FROM festivals;
  > 4개 테이블 860 / 1,135 / 59,441 / 3,649, sido_code · name_key 빈 곳 없음
# 세종 축제 데이터를 본다
MariaDB [tourdb]> SELECT name, sido, sigungu, sido_code, sigungu_code, start_date, end_date-> FROM festivals WHERE sido LIKE '세종%' ORDER BY start_date DESC;
  > 축제 4건(세종한글축제 2026-10-09~10-11 등), 관광지 0, 개최계획 18 / sido_code = 36110
```

> 검색 기간 안에 세종한글축제가 있으므로 원래는 1건 이상 나와야 한다

### 2) 감사 로그로 백엔드 접속 확인

```bash
# 백엔드(10.10.56.101)가 DB1 에 로그인은 되는지 감사 로그에서 본다
[root@dbserver1 ~]# grep tour_reader /var/log/mariadb/server_audit.log | tail -5
  > 18:36 CONNECT 성공(끝 숫자 0) 여러 번
```

> 끝 숫자가 0 이면 접속 성공 = 비밀번호 · 방화벽은 정상

```bash
# 접속 실패 기록을 본다
[root@dbserver1 ~]# grep FAILED_CONNECT /var/log/mariadb/server_audit.log | tail -5
  > 오늘 실패 기록 없음
```

> 한계: 감사 로그는 접속만 기록하고 SELECT 는 기록하지 않는다 → 3) 으로 간다

### 3) general log 로 실제 쿼리 확인

```bash
# general log 를 켠다 (서버에 들어온 모든 쿼리를 기록)
[root@dbserver1 ~]# mariadb -e "SET GLOBAL general_log_file='/var/log/mariadb/general.log';SET GLOBAL general_log=ON;"
```

> 부하가 커서 확인할 때만 잠깐 켠다

> 켠 뒤 프론트에서 세종 검색을 한 번 한다

```bash
# 백엔드 계정이 보낸 기록 수를 센다
[root@dbserver1 ~]# grep -c 'tour_reader' /var/log/mariadb/general.log
  > 0
# 들어온 쿼리를 본다
[root@dbserver1 ~]# grep 'Query' /var/log/mariadb/general.log | grep -v 'general_log' | tail
  > 없음
# general log 를 꼭 끈다
[root@dbserver1 ~]# mariadb -e "SET GLOBAL general_log=OFF;"
# 꺼졌는지 확인한다
[root@dbserver1 ~]# mariadb -e "SHOW VARIABLES LIKE 'general_log';"
  > OFF
```

> OFF 면 성공

- 결론: 검색하는 동안 백엔드가 DB1 에 보낸 쿼리가 0건입니다.
- DB1 이 아니라 백엔드 문제입니다.
- 주의 : ① 검색 API 가 DB1 을 조회하는지 ② 프론트 region=36 → DB1 세종 코드 36110 변환.

### 4) 마무리 백업

```bash
# 12:30 자동 백업 이후 변경(24 · 25장 · 31~34쪽)이 많아서 수동으로 백업한다
[root@dbserver1 ~]# /usr/local/bin/backup_tourdb.sh
# 백업 기록의 마지막 줄을 본다
[root@dbserver1 ~]# tail -1 /BACKUP/mariadb/backup.log
  > 2026-11-10 19:05:21 OK /BACKUP/mariadb/tourdb_2026-11-10_1905.sql.gz
```

> OK 가 보이면 성공

## 28. 운영정보 칸 추가 (수용인원 capacity)

- 상세 화면 운영정보가 대부분 「정보 없음」이라, 정제 때 뺀 원본 칸 중 수용인원을 되살립니다.
- 운영정보 2개 = 주차(parking, 이미 있음) + 수용인원(capacity, 이번에 추가).

### 1) 백업 + SQL 파일 만들기 (/root/add_ops.sql)

```bash
# places 를 바꾸기 전에 백업한다 (되돌리기 : mariadb tourdb < 이 파일)
[root@dbserver1 ~]# mkdir -p /root/backup/db1
[root@dbserver1 ~]# mariadb-dump --single-transaction tourdb places > /root/backup/db1/places_before_ops_1111.sql
[root@dbserver1 ~]# ls -lh /root/backup/db1/places_before_ops_1111.sql
```

> 크기가 0 이 아니면 성공

```bash
# SQL 파일을 만든다 ('EOF' 따옴표 : 안의 ` 기호를 그대로 넣음)
[root@dbserver1 ~]# cat > /root/add_ops.sql << 'EOF'
USE tourdb;
-- IF NOT EXISTS : 다시 실행해도 에러 없음
ALTER TABLE places
  ADD COLUMN IF NOT EXISTS capacity INT UNSIGNED NULL COMMENT '수용인원수 (0 = 정보 없음)' AFTER parking;-- src_raw_id(원본 행 번호)로 원본과 1:1 연결해서 값 채우기UPDATE places p JOIN raw_spot_std r ON r.raw_id = p.src_raw_idSET p.capacity = f_int(r.`수용인원수`);-- [확인 1] 성공 기준 : 전체 860, 수용_NULL 0SELECT COUNT(*) AS 전체, SUM(capacity IS NULL) AS 수용_NULL,SUM(capacity = 0) AS 수용_0, SUM(parking = 0) AS 주차_0FROM places;-- [확인 2] 예시 3행SELECT name, parking, capacity FROM places WHERE capacity > 0 LIMIT 3;
EOF
```

> 파일 첫 줄이 USE tourdb 라서 26장 2) · 34쪽 8번처럼 DB 이름 없이 실행해도 된다

### 2) 실행 + 결과

```bash
# -t : 결과를 표 모양으로 출력
[root@dbserver1 ~]# mariadb -t < /root/add_ops.sql
  > 전체 860 / 수용인원 있음 840 / 수용_0 20 / 주차_0 98
```

> 0 은 원본에 "0" 으로 적힌 「정보 없음」 (화면에는 「정보 없음」으로 표시)

> 백엔드 계정은 tourdb.* SELECT 권한이라 새 칸도 바로 읽을 수 있다

> general log 로 본 결과 : 처음에는 백엔드가 places 에서 parking · manager_tel 만 읽고 capacity 는 안 읽었다 → Backend 쿼리에 capacity 반영 필요

> 반영 완료 (11/12) : 백엔드가 capacity 를 상세 화면에 내보낸다 (0 은 null 로 보내 「정보 없음」표시)

> 다시 정제할 때 : 26장 2) · 34쪽 실행 순서 8) 에 추가돼 있다

## 29. 물리 백업 실습 (전체 · 증분 · 차등 + 장애 복구)

- 6장 · 12쪽의 논리 백업(mariadb-dump)은 테이블 단위 복구용입니다.
- DB 전체를 되살리는 용도로 물리 백업(mariadb-backup)을 더합니다.

### 1) 준비 확인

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

### 2) 전체 → 증분 2번 → 차등 + 크기 비교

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

> 고른 방식 : 전체 + 증분 (증분은 전체의 약 3~9%, 공간 약 90% 절약. DB 가 작아 복구 단계가 많아도 1~2분)

### 3) 장애 재현 + 복구 (전체 + 증분1 + 증분2)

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

> 걸린 시간 약 1~2분. 복구 직후 업그레이드 경고 → mariadb-upgrade 실행 → already upgraded (문제없음)

### 4) 트러블슈팅 : 복구 후 웹 검색 실패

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

## 30. 백업 자동화 + 백업 서버(106) 원격 보관

### 1) 물리 백업 스크립트 (/usr/local/bin/backup_xb.sh)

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
find $BASE -maxdepth 1 -type d \( -name 'full_*' -o -name 'inc_*' \) -mtime +14 -exec rm -rf{} +
EOF
[root@dbserver1 ~]# chmod 700 /usr/local/bin/backup_xb.sh
# 직접 실행해 본다 (전체 → 1분 뒤 증분)
[root@dbserver1 ~]# /usr/local/bin/backup_xb.sh full; sleep 60; /usr/local/bin/backup_xb.shinc
[root@dbserver1 ~]# cat /BACKUP/xb/xb.log
  > OK full / OK inc
[root@dbserver1 ~]# du -sh /BACKUP/xb/*_*
  > full 252M / inc 6.7M
```

### 2) 백업 서버(106) 준비 + 복사 스크립트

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

### 3) systemd 타이머로 자동 실행 (cron 대체)

- cron 대신 systemd 타이머를 쓴 이유 : Persistent=true 로 PC 가 꺼져서 못 돌린 백업을 다음에 켜질 때 바로 실행합니다(밤에 꺼지는 강의실 PC).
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
[root@dbserver1 ~]# mk backup-tourdb    "MariaDB logical backup"      "/usr/local/bin/backup
_tourdb.sh"   "*-*-* 12:30:00"
[root@dbserver1 ~]# mk backup-xb-full   "MariaDB physical full backup" "/usr/local/bin/backup
_xb.sh full" "Mon 12:00"
[root@dbserver1 ~]# mk backup-xb-inc    "MariaDB physical incremental" "/usr/local/bin/backup
_xb.sh inc" "Tue..Fri 12:00"
[root@dbserver1 ~]# mk backup-offsite   "Copy backups to backupserver" "/usr/local/bin/backup
_offsite.sh" "Mon..Fri 13:00"
# 같은 백업이 두 번 돌지 않게 기존 cron 삭제 → 타이머 켜기
[root@dbserver1 ~]# rm -f /etc/cron.d/backup_tourdb /etc/cron.d/backup_xb
[root@dbserver1 ~]# systemctl daemon-reload
[root@dbserver1 ~]# systemctl enable --now backup-tourdb.timer backup-xb-full.timer backup-xb-inc.timer backup-offsite.timer
# 실행할 명령 경로 확인
[root@dbserver1 ~]# grep ExecStart /etc/systemd/system/backup-*.service
```

> 4줄이 나오면 성공

### 4) 확인 + 실습 폴더 정리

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

> 개선 방향 : 바이너리 로그로 원하는 시점 복구(PITR), 다른 PC · 클라우드로 복사, 실패 시 알림(→ 31장 · 40쪽)

```bash
# 실습 폴더 삭제 (backup_test 테이블은 시연용으로 남김)
[root@dbserver1 ~]# rm -rf /BACKUP/xb_test
```

## 31. 백업 결과 Slack 알림 (systemd OnSuccess / OnFailure)

- 같은 작업 순서가 파트 9 알림 14-6 · 201쪽 에 있습니다.
- 백업이 실패해도 xb.log 에만 남아 아무도 모르는 문제를 막습니다.
- 백업 서비스 파일은 그대로 두고 「백업 서비스가 끝나면 알림 서비스 실행」만 연결합니다(DB2 ·Backend 와 같은 방법, 알림 채널 #tour-alert).

### 1) 배경 + 사전 확인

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

### 2) 트러블슈팅 : 실패해도 성공(0)으로 끝나는 스크립트 수정

- 30장 1) · 38쪽의 backup_xb.sh 는 mariadb-backup 이 실패해도 FAIL 기록 → 폴더 삭제 → 마지막find 성공 → 종료 코드 0 이 되어, systemd 가 「성공」으로 보고 실패했는데 ✅ 알림이 갑니다.
- 실패하면 RC=1 을 기억해 두고 마지막에 exit $RC 로 끝내게 고칩니다.
- 결과 줄은 tee -a 로 로그 파일과 화면(journal)에 같이 내보내 알림의 「마지막 로그」에 크기가 붙게합니다.

```bash
# 백업이 도는 중에 덮어쓰지 않기 : inactive 일 때 수정
[root@dbserver1 ~]# systemctl is-active backup-xb-inc.service
[root@dbserver1 ~]# cat > /usr/local/bin/backup_xb.sh << 'EOF'
#!/bin/bash
# 물리 백업: backup_xb.sh full | inc
set -o pipefail; umask 077
BASE=/BACKUP/xb; LOG=$BASE/xb.log; NOW=$(date +%F_%H%M); mkdir -p $BASE
RC=0                                                    # 결과 코드 0=성공 1=실패 (추가)
if [ "$1" = full ]; then T=$BASE/full_$NOW; OPT=""
else LAST=$(ls -dt $BASE/full_* $BASE/inc_* 2>/dev/null | head -1)   # 직전 백업이 기준
     [ -z "$LAST" ] && { echo "$(date '+%F %T') FAIL 전체 백업 없음" | tee -a $LOG; exit 1; }T=$BASE/inc_$NOW; OPT="--incremental-basedir=$LAST"; fi
# tee -a : 로그 파일에 쓰면서 화면(journal)에도 출력 → Slack 알림에 이 줄이 붙음
if mariadb-backup --backup --target-dir=$T $OPT >> $BASE/xb_detail.log 2>&1
then echo "$(date '+%F %T') OK   $1 $T ($(du -sh $T | cut -f1))" | tee -a $LOG
else echo "$(date '+%F %T') FAIL $1 $T" | tee -a $LOG; rm -rf $T; RC=1; fi
# 14일 지난 백업 자동 삭제
find $BASE -maxdepth 1 -type d \( -name 'full_*' -o -name 'inc_*' \) -mtime +14 -exec rm -rf{} +exit $RC                                                # 실패면 1로 끝남 (추가)
EOF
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

### 3) Webhook URL 저장 + 알림 스크립트 복사

- Webhook URL 은 Slack 채널에 글을 쓸 수 있는 비밀 주소라 문서 · 캡처 · 발표 자료 · 이 워크북에남기지 않습니다.
- 저장 명령은 파트 9 의 14-1 ② 와 같습니다.

```bash
# Webhook URL 을 권한 600 파일로 저장한다 (이 줄만 따로 붙여 넣고, 물음이 나오면 URL 을 붙여 넣는다. 화면에는 안 보임)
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

### 4) 알림 서비스 2개 + 백업 서비스에 연결

```bash
[root@dbserver1 ~]# U=backup-xb-inc
# 성공 알림 서비스 (템플릿 : %i 자리에 백업 서비스 이름이 들어감)
[root@dbserver1 ~]# cat > /etc/systemd/system/slack-notify-ok@.service <<'EOF'
[Unit]
Description=Slack 알림 (성공): %i
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/slack-notify.sh ok %i
EOF
# 실패 알림 서비스
[root@dbserver1 ~]# cat > /etc/systemd/system/slack-notify-fail@.service <<'EOF'
[Unit]
Description=Slack 알림 (실패): %i
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/slack-notify.sh fail %i
EOF
# 증분 백업 서비스에 연결 (원래 서비스 파일은 그대로, 덧붙임 설정 파일 .d/slack.conf 만 추가)
```

> %N : 이 설정이 붙은 서비스 이름으로 자동으로 바뀐다

```bash
[root@dbserver1 ~]# mkdir -p "/etc/systemd/system/$U.service.d"
[root@dbserver1 ~]# cat > "/etc/systemd/system/$U.service.d/slack.conf" <<'EOF'
[Unit]
OnSuccess=slack-notify-ok@%N.service
OnFailure=slack-notify-fail@%N.service
EOF
[root@dbserver1 ~]# systemctl daemon-reload
[root@dbserver1 ~]# systemctl show -p OnSuccess,OnFailure "$U.service"
  > OnSuccess=slack-notify-ok@backup-xb-inc.service
  > OnFailure=slack-notify-fail@backup-xb-inc.service
```

> [트러블슈팅] 이 단계를 건너뛰고 시험부터 하면 Unit slack-notify-fail@backup-xb-inc.service not found (알림 서비스 파일이 아직 없어서) → 4) 를 먼저 실행

### 5) 시험 + 결과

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

> 결과 (2026-11-12) : 🔔 12:06 연결확인 → 🚨 실패 미리 보기 → ✅ 12:10 실제 증분 백업, 3개 모두 #tour-alert 에 도착

> ✅ 알림에 시작 · 종료 시각 + 마지막 로그(OK inc … 6.7M)가 붙음 = 고친 스크립트로 실행됨

### 6) 전체 백업에도 연결 (작업서 범위 밖, 추가)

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

> 시험으로 전체 백업은 돌리지 않는다 (250MB 추가 + 이후 증분 기준이 바뀜) → 11/16(월) 12:00 알림으로 확인

```bash
# 되돌리기 (알림만 끄기, 백업은 그대로 돎) — 필요할 때만
[root@dbserver1 ~]# rm -f /etc/systemd/system/backup-xb-inc.service.d/slack.conf && systemctl daemon-reload
```

## 32. Master → Slave 복제 (DB1 → 106 스탠바이)

- 초기 데이터를 옮기는 방법은 두 가지입니다 — 물리 백업(mariadb-backup) 복구, 또는 mariadb-dump --all-databases 가져오기.
- 이 워크북은 물리 백업 복구 방식입니다(아래 3)의 GTID 0-1-2 와 의 gtid_slave_pos 가 이어짐).

```text
구분      내용
구성      DB1 10.10.56.102 = Master / 백업 서버 10.10.56.106 = Slave (스탠바이, 읽기 전용)
원리      DB1 이 바뀐 내용을 바이너리 로그(binlog)에 기록 → 106 이 그 로그를 읽어 와서 똑같이 실행
백업과     백업 = 되돌리기(실수로 지운 것 복구) / 스탠바이 = 대신하기(서버 장애 때 바로 넘어감). 실수로 지운
차이      것은 106 에서도 같이 지워지므로 29~31장 · 36~43쪽 백업은 그대로 둔다
장애 때 Slave 를 Master 로 승격하지 않는다. Backend 가 읽기만 Slave 로 돌린다 (33장 · 45쪽 · Backend 17장 · 173쪽)
```

### 1) 구성 + 106 준비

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

### 2) DB1 Master 설정 (바이너리 로그 + 복제 계정 + 방화벽)

```bash
# [DB1 에서] 지금 상태
[root@dbserver1 ~]# mariadb -e "SHOW VARIABLES WHERE Variable_name IN ('log_bin','server_i
d','gtid_domain_id');"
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
# 복제 전용 계정 : 106 에서만 접속 / REPLICATION SLAVE = 바이너리 로그 읽기만 (데이터 조회 · 수정불가)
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

### 3) 초기 데이터 옮기기 (DB1 전체 백업 → 106)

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

### 4) 복제 시작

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

> MASTER_CONNECT_RETRY = 10 을 더하면 Master 가 죽었다 살아날 때 10초마다 다시 붙는다 (기본 60초)

### 5) 동작 확인 + 정리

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

> 주의 : read_only 는 일반 계정만 막고 root 는 106 에서도 쓸 수 있다 → 106 에 직접 INSERT · UPDATE 하면 DB1 과 달라져 복제가 멈출 수 있다 (하지 않기)

> 106 에서 STOP SLAVE → read_only OFF → 백엔드 접속 주소를 106 으로 바꾸는 「승격」 방식은 쓰지않는다. 장애 때는 33장 · 45쪽 방식(Backend 자동 전환)을 쓴다

> 되돌리기 : [106] STOP SLAVE; RESET SLAVE ALL; / [DB1] 99-replication.cnf 삭제 후 재시작

## 33. Backend 자동 전환 + 장애 전환 시험 (DB1 장애 때 106 으로 접속)

```text
상황         Backend 가 읽는 곳                         복제 상태
평소         Master .102                            Master 의 변경이 Slave 로 계속 복사됨
Master 장   Slave .106 — Backend 가 자동으로 변경         멈춤 (Slave 가 Master 에 10초마다 다시 붙으려고 시
애                                                 도)
상황         Backend 가 읽는 곳                           복제 상태
Master 복   Master .102 — Backend 가 자동으로 되돌          자동으로 다시 이어짐
구          림
```

### 1) 개념 + 방식 선택 (33-1)

> 목표 : 마스터(DB1, 102)가 죽어도 서비스(검색 · 상세)가 멈추지 않게 (복제만으로는 부족)

> 방식 : DB 서버끼리 역할을 바꾸는 「승격」이 아니라, Backend 가 접속할 주소를 스스로 고르는 방식

> 평소      : Backend → DB1(102)

> DB1 장애 : Backend → 106 (자동). 106 은 Slave · read_only 그대로 (승격 X, keepalived X)

> DB1 복구 : Backend → DB1(102) 로 자동 복귀

> 이 방식을 고른 이유

> - 106 을 승격하면 DB1 이 살아났을 때 둘 다 마스터가 되는 문제(되돌리기 어려움)가 생김

> - 우리 서비스는 조회(SELECT)만 하므로 장애 중에도 Slave 로 충분 (검색 때 DB1 에 쓰지 않음)

> - 바꾸는 곳이 Backend 파일 3개뿐이고, 원래대로 돌리기 쉬움

> 한계 : 장애 중에는 조회만 가능 (106 은 read_only)

> 사용 판 : Rocky Linux 10.2 / MariaDB 10.11.18 / Python 3.12.15 / PyMySQL 1.2.3 / FastAPI0.162.0

### 2) 사전 확인 + 원본 백업 (Backend 101, 33-2)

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

### 3) 설정 두 줄 추가 (.env · config/settings.py, 33-3)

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

### 4) db/mariadb.py 교체 — 자동 전환 코드 (33-4)

> 동작 규칙

> ① 접속할 때마다 Master(102) 먼저 시도

> ② 실패하면 바로 Slave(106) 로 접속 + 로그 [MariaDB 전환] master → slave

> ③ 실패 후 10초 동안은 Master 를 건너뛰고 바로 106 (매번 실패를 기다리지 않게)

> ④ 10초가 지나면 Master 를 다시 시도 → 성공하면 [MariaDB 전환] slave → master

> 주의 : 한 번에 붙여 넣으면 터미널에서 잘린다 → 3블록으로 나눠서 (cat > / cat >> / cat >>)

> 붙여 넣은 뒤 ls -l(날짜 · 크기) · grep · tail 로 실제로 바뀌었는지 꼭 확인 (9) ①)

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

### 5) 반영 확인 + 문법 검사 + 재시작 (33-5)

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

### 6) 장애 시험 준비 — 106 상태 + 창 4개 (33-6)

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

### 7) 장애 시험 — 웹 경로 (2026-11-13 19:47~19:51, 33-7)

```bash
# [Frontend 에서] 브라우저와 같은 경로로 1초마다 요청하고 파일로도 저장한다 (tee)
```

> /api/health           : 본문의 "mariadb":true 확인 (상태 코드는 항상 200이라 코드만 보면 안됨)

> /api/search           : 실제 통합 검색 (DB 실패 시 503)

> /api/places/db1-f343 : DB1 축제 테이블만 조회하는 상세 → 장애 중 200이면 106 이 응답한 것

> https + -k : http 는 301 로 https 이동, 실습용 자체 인증서라 확인 건너뜀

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

### 8) 결과 + 성공 판단 근거 (33-8)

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

> 서버 전원 · 네트워크 장애는 응답이 없어 db_timeout 3초 대기 후 전환 (시험 안 함)

> 복귀는 요청이 들어올 때 Master 를 다시 시도하는 방식 (백그라운드 감시 없음)

### 9) 트러블슈팅 (33-9)

```text
증상                    원인                      해결
① mariadb.py 가 _swi 긴 코드를 한 번에 붙여 넣           재시작 전이라 서비스 영향 없음. 백업으로 복구 후 3블록
tch_to 중간에서 끊기고 어 잘림                          으로 나눠 붙여 넣기. 붙여 넣은 뒤 ls -l · grep · tail
끝부분이 한 줄로 뭉개                                  로 확인 (안 바뀐 상태의 문법 검사는 원래 코드를 검사한
짐                                             것)
② localhost /health   health.py 는 DB 가 죽어도    본문 "mariadb":true + 실제 검색 · 상세 API + 웹 경로
응답 코드만 확인             상태 코드를 항상 200 으로        로 확인
                      줌 (DB 상태는 본문으로만)
증상                    원인                        해결
③ curl 결과 301 169B    Frontend Nginx 가 http →   처음부터 https:// + -k
                      https 로 이동시킴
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

### 10) 증거 보관 + 스냅샷 + 되돌리기 (33-10)

> VirtualBox 스냅샷 : VM 8대 모두 켠 상태로 「자동전환 완료」 (backup 스냅샷 다음)

> 설명 : DB1 자동 전환(.102→.106) 적용, 장애 시험 성공

> 찍는 순서 : DB 서버 먼저 연달아 (db_server1 → db_server1_backup → db_server2 · rs2 · rs3)→ backend → frontend → monitoring

```bash
# 되돌리기 : mariadb.py 만 되돌려도 원래 동작 (.env · settings.py 는 남아 있어도 영향 없음)
[root@backendserver ~]# cd /opt/tour-backend
[root@backendserver tour-backend]# cp -p db/mariadb.py.bak_20261113 db/mariadb.py
[root@backendserver tour-backend]# systemctl restart tour-backend
```

### 11) 하지 말아야 할 것

```text
하지 말 것                                                  이유
Master 장애 때 Slave 에서 STOP SLAVE · RESET SLAVE ALL       읽기만 하는 서비스라 필요 없음. 하면 Master 로
· read_only=OFF (승격)                                    되돌리기가 복잡해짐
Slave 에 직접 쓰기 (INSERT · UPDATE · CREATE)                복제가 충돌로 멈춤 (Slave_SQL_Running: No)
server_id 를 두 서버에 같게                                    복제가 동작하지 않음
원본 CSV 다시 적재 · 정제를 Slave 에서                             적재 · 정제는 Master 에서만. Slave 는 자동으로
                                                        따라옴
```

### 12) 복제가 이상할 때

```text
증상 (Slave SHOW SLAVE STATUS      원인                       해결
\G)
Slave_IO_Running: Connecting,    Master 가 꺼짐 / Master     Master 상태 · 32장 2) · 43쪽 방화벽 확인
Last_IO_Error 에 Can't connect    방화벽에 .106 없음
Last_IO_Error 에 Access denied    repl 계정 · 비밀번호 ·         32장 2) · 43쪽 다시 확인
                                 접속 주소 오류
Slave_SQL_Running: No, Last_SQ   Slave 에 직접 쓴 적이 있        32장 3) · 44쪽 부터 다시
L_Error 에 Duplicate entry 등      음 / 출발 위치(GTID) 오
                                 류
Last_IO_Error 에 binlog … not     Master binlog 가 지워졌      32장 3) · 44쪽 부터 다시
found                            거나 GTID 가 맞지 않음
증상 (Slave SHOW SLAVE STATUS   원인                       해결
\G)
Backend 가 Slave 에 못 붙음        Slave 방화벽에 .101 없음       2) 의 3306 OPEN 확인, SELECT user,host FRO
                              / 계정 없음                  M mysql.user; 에 tour_reader@10.10.56.10
                                                       1
```

## 34. 복제 상태 Slack 알림 (106, 1분마다)

- 알림 스크립트는 31장 · 40쪽과 같은 slack-notify.sh, 채널 #tour-alert.

### 1) 배경 + 동작 방식 (34-1)

```text
배경                무엇이 문제인가
① 33장 · 45쪽 자     DB1 이 죽어도 Backend 는 106 에 붙어 「정상」으로 보인다. health 도 mariadb:true, Back
동 전환              end 감시 알림(14-5)도 「DB1 ok」 로 나올 수 있다 → DB1 장애가 안 보임
② 복제가 멈춘 채        106 이 예전 데이터로 응답하게 된다
DB1 이 죽으면
```

- 해결 : 106 에서 1분마다 복제 상태를 보고, 상태가 바뀔 때만 #tour-alert 에 알립니다.

```text
상태           기준                                                 알림
정상           Slave_IO_Running Yes + Slave_SQL_Running Yes + 지   —
             연 60초 이하
정상 → 이상      위 기준이 깨짐 (DB1 장애 · 복제 멈춤 둘 다)                      🚨 [dbserver1backup] MariaDB복제
                                                                실패
이상 → 정상      다시 기준을 채움                                          ✅ [dbserver1backup] MariaDB복제
                                                                성공
같은 상태가       —                                                  보내지 않음 (1분마다 같은 알림이 쌓이
계속                                                              지 않게)
```

### 2) 알림 스크립트 · Webhook 준비 + 시험 메시지 (34-2)

```bash
# [DB1 에서] 알림 스크립트와 Webhook 파일을 106 으로 복사한다 (백업용 SSH 키, -p : 권한 그대로)
[root@dbserver1 ~]# scp -i /root/.ssh/id_backup -p /usr/local/sbin/slack-notify.sh root@10.10.56.106:/usr/local/sbin/
[root@dbserver1 ~]# scp -i /root/.ssh/id_backup -p /root/.slack_webhook root@10.10.56.10
6:/root/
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

### 3) 복제 확인 스크립트 /usr/local/bin/repl_check.sh (34-3)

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
  > if [ "$IO" = Yes ] && [ "$SQL" = Yes ] && [[ "$LAG" =~ ^[0-9]+$ ]] && [ "$LAG" -le 60 ];then NOW=OK; else NOW=BAD; fi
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

### 4) systemd 타이머로 1분마다 실행 (34-4)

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

### 5) 시험 + 결과 (34-5)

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

> 주의 : 자동 전환 뒤에는 Backend 알림의 「DB1 ok」 만으로 DB1 상태를 판단하지 않는다 → DB1 장애는106 복제 알림(🚨 MariaDB복제 실패)으로 확인

```bash
# 되돌리기 (알림만 끄기) — 필요할 때만
[root@dbserver1backup ~]# systemctl disable --now repl-check.timer
```

