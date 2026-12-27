# DB2 · MongoDB

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

- 기준: Rocky Linux 10.2.

## 0. 이 파트로 만드는 것

- DB2 는 한국관광공사 Open API(TourAPI)에서 받은 JSON 을 MongoDB 8.0 의 tourdb 에 원본 그대로 저장하는 서버입니다.
- 수집은 DB2 안의 Python 스크립트(/opt/tour-collector)가 하고, 27017 포트는
Backend(10.10.56.101)에서 오는 연결만 허용합니다.

```text
서버                                IP                   이 파트에서의 역할
DB2 (dbserver2)                   10.10.56.103       MongoDB 8.0 · 수집 스크립트
Backend (backendserver)           10.10.56.101       27017 로 DB2 를 읽는 쪽
DB1 (dbserver1)                   10.10.56.102       /etc/hosts 에 이름만 등록
Frontend                          10.10.56.100       /etc/hosts 에 이름만 등록
```

```text
계정                자리        권한
root              admin     root (관리용)
tour_reader       tourdb    read (Backend 조회용)
tour_writer       tourdb    readWrite, 127.0.0.1 에서만 로그인 (수집 · 정제용)
```

## 1. 시스템 설정

### 1) 현재 상태 확인

```bash
# OS 이름과 버전을 확인한다
[root@db2 ~]# grep -E '^(NAME|VERSION)=' /etc/os-release
# 네트워크 카드별 상태와 IP 를 확인한다
[root@db2 ~]# ip -br addr
# 기본 경로(인터넷으로 나가는 길)를 확인한다
[root@db2 ~]# ip route
# 인터넷 연결을 확인한다
[root@db2 ~]# ping -c 2 8.8.8.8
```

> NAT 어댑터가 켜졌는지 보는 것이다

```bash
# DNS(이름 → IP 변환)를 확인한다
[root@db2 ~]# getent hosts repo.mongodb.org
```

> MongoDB 저장소 주소가 IP 로 바뀌면 성공

```bash
# 방화벽 상태와 현재 허용 목록을 확인한다
[root@db2 ~]# firewall-cmd --state; firewall-cmd --list-all
# SELinux 모드를 확인한다
[root@db2 ~]# getenforce
# 디스크 · 메모리 여유를 확인한다
[root@db2 ~]# df -h /; free -h
# MongoDB 가 이미 설치돼 있는지 확인한다
[root@db2 ~]# rpm -q mongodb-org
```

### 2) 패키지 업데이트

```bash
# 업데이트할 패키지가 있는지 목록을 확인한다
[root@db2 ~]# dnf check-update
# 전체 패키지를 업데이트한다
[root@db2 ~]# dnf -y upgrade
# 재부팅이 필요한지 확인한다
[root@db2 ~]# dnf needs-restarting -r
```

> 커널 · 핵심 라이브러리가 바뀌었는지 알려 준다

### 3) 기본 도구 설치

```bash
# 이미 설치된 도구가 있는지 확인한다
[root@db2 ~]# rpm -q vim-enhanced git curl nmap-ncat policycoreutils-python-utils bash-completion
# 기본 도구를 한꺼번에 설치한다
[root@db2 ~]# dnf -y install vim-enhanced git curl nmap-ncat policycoreutils-python-utils bash-completion
```

> 이미 있는 것은 건너뛴다

```bash
# 설치 결과를 다시 확인한다
[root@db2 ~]# rpm -q vim-enhanced git curl nmap-ncat policycoreutils-python-utils bash-completion
# 명령이 실제로 실행되는지 버전으로 확인한다
[root@db2 ~]# vim --version | head -1; git --version; curl --version | head -1; nc --version; semanage --help | head -1
```

### 4) 시간설정

```bash
# 현재 시간대와 시간 동기화 상태를 확인한다
[root@db2 ~]# timedatectl
# chrony 설치 여부를 확인한다
[root@db2 ~]# rpm -q chrony
# chrony 를 설치한다
[root@db2 ~]# dnf -y install chrony
```

> 이미 있으면 건너뛴다

```bash
# 시간대를 서울로 설정한다
[root@db2 ~]# timedatectl set-timezone Asia/Seoul
```

> 이미 서울이어도 그대로 유지된다

```bash
# chronyd 를 자동 시작으로 등록하고 바로 실행한다
[root@db2 ~]# systemctl enable --now chronyd
# 설정 결과를 다시 확인한다
[root@db2 ~]# timedatectl
# chronyd 자동 시작 · 실행 상태를 확인한다
[root@db2 ~]# systemctl is-enabled chronyd; systemctl is-active chronyd
# 시간 서버와 동기화되고 있는지 확인한다
[root@db2 ~]# chronyc sources
# 동기화 상태 요약을 확인한다
[root@db2 ~]# chronyc tracking | grep -E 'Reference ID|System time|Leap status'
```

### 5) 호스트이름 설정

```bash
# 고정 호스트 이름을 확인한다
[root@db2 ~]# hostnamectl --static
# 원본 백업 폴더를 만든다
[root@db2 ~]# mkdir -p /root/backup/hosts
```

> Backend 와 같은 /root/backup 규칙이다

```bash
# /etc/hosts 원본을 백업한다
[root@db2 ~]# cp -p /etc/hosts /root/backup/hosts/hosts.orig
```

> -p 는 권한 · 시간을 유지한다

```bash
# 현재 /etc/hosts 내용을 확인한다
[root@db2 ~]# cat /etc/hosts
# 이미 등록된 내부망 줄이 있는지 확인한다
[root@db2 ~]# grep '10.10.56.' /etc/hosts
```

> 아무것도 안 나와야 다음 명령으로 추가한다

```bash
# 4대 서버 이름을 /etc/hosts 끝에 추가한다
[root@db2 ~]# cat >> /etc/hosts << 'EOF'
  > 10.10.56.100 frontend
  > 10.10.56.101 backendserver.cloud.com backendserver backend
  > 10.10.56.102 dbserver1.cloud.com dbserver1 db1
  > 10.10.56.103 dbserver2.cloud.com dbserver2 db2
  > EOF
# 추가된 내용을 확인한다
[root@db2 ~]# cat /etc/hosts
# 이름으로 IP 를 찾을 수 있는지 확인한다
[root@db2 ~]# getent hosts frontend backend db1 db2
# 내부망으로 각 서버에 닿는지 확인한다
[root@db2 ~]# ping -c 1 -W 2 frontend; ping -c 1 -W 2 backend; ping -c 1 -W 2 db1
```

## 2. 방화벽설정

### 1) 현재 규칙 확인

```bash
# 기본 zone 과, 지금 어느 zone 에 어떤 카드가 붙어 있는지 확인한다
[root@db2 ~]# firewall-cmd --get-default-zone; firewall-cmd --get-active-zones
# 지금 적용 중인 규칙(runtime)을 확인한다
[root@db2 ~]# firewall-cmd --list-all
# 재부팅 후에도 남는 규칙(permanent)을 확인한다
[root@db2 ~]# firewall-cmd --permanent --list-all
```

> 위 결과와 같아야 한다

```bash
# 지금 열려서 연결을 기다리는 TCP 포트와 프로그램을 확인한다
[root@db2 ~]# ss -tlnp
# cockpit 소켓이 켜져 있는지 확인한다
[root@db2 ~]# systemctl is-enabled cockpit.socket; systemctl is-active cockpit.socket
```

> 방화벽에서 막아도 프로그램은 따로 남아 있다

### 2) 불필요한 서비스 제거

```bash
# 사용자 설정 zone 파일이 있는지 확인한다
[root@db2 ~]# ls -l /etc/firewalld/zones/
```

> 없으면 기본값을 쓰는 중이다

```bash
# 방화벽 설정 백업 폴더를 만든다
[root@db2 ~]# mkdir -p /root/backup/firewalld
# zone 설정 폴더를 통째로 백업한다
[root@db2 ~]# cp -rp /etc/firewalld/zones /root/backup/firewalld/zones.orig
```

> 권한 · 시간을 유지한다

```bash
# cockpit(9090) 허용을 제거한다
[root@db2 ~]# firewall-cmd --permanent --remove-service=cockpit
```

> --permanent 라 재부팅 후에도 유지된다

```bash
# dhcpv6-client 허용을 제거한다
[root@db2 ~]# firewall-cmd --permanent --remove-service=dhcpv6-client
```

> 재부팅 후에도 유지된다

```bash
# permanent 규칙을 지금 적용한다
[root@db2 ~]# firewall-cmd --reload
# 적용 중인 서비스를 확인한다
[root@db2 ~]# firewall-cmd --list-services
# 재부팅 후 남을 서비스를 확인한다
[root@db2 ~]# firewall-cmd --permanent --list-services
# 인터넷(NAT)이 여전히 되는지 확인한다
[root@db2 ~]# ping -c 1 -W 2 8.8.8.8
```

> 3장 · 59쪽 설치에 필요하다

### 3) Backend 포트 허용

```bash
# 이미 27017 관련 규칙이 있는지 확인한다
[root@db2 ~]# firewall-cmd --permanent --list-rich-rules; firewall-cmd --permanent --list-ports
```

> 아무것도 안 나와야 정상

```bash
# Backend(10.10.56.101)에서 오는 27017/tcp 만 허용한다
[root@db2 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.56.101" port port="27017" protocol="tcp" accept'
```

> 재부팅 후에도 유지된다

```bash
# permanent 규칙을 지금 적용한다
[root@db2 ~]# firewall-cmd --reload
# 적용 중인 rich rule 을 확인한다
[root@db2 ~]# firewall-cmd --list-rich-rules
# 재부팅 후 남을 rich rule 을 확인한다
[root@db2 ~]# firewall-cmd --permanent --list-rich-rules
# 27017 이 포트 전체로 열려 있지 않은지 확인한다
[root@db2 ~]# firewall-cmd --list-ports
```

> 비어 있어야 한다

### 4) 최종 규칙 확인

```bash
# 적용 중인 public zone 전체 규칙을 확인한다
[root@db2 ~]# firewall-cmd --list-all
# 재부팅 후 남을 public zone 전체 규칙을 확인한다
[root@db2 ~]# firewall-cmd --permanent --list-all
# 실제로 저장된 zone 설정 파일 내용을 확인한다
[root@db2 ~]# cat /etc/firewalld/zones/public.xml
# firewalld 가 재부팅 후 자동으로 켜지는지 확인한다
[root@db2 ~]# systemctl is-enabled firewalld; systemctl is-active firewalld
```

## 3. MongoDB 설치

### 1) 공식 문서 및 저장소 확인

```bash
# 예전에 만든 MongoDB 저장소 파일이 있는지 확인한다
[root@db2 ~]# ls /etc/yum.repos.d/ | grep -i mongo
```

> 아무것도 안 나와야 정상

```bash
# RHEL 10용 MongoDB 8.0 저장소에 접속되는지 확인한다
[root@db2 ~]# curl -sI https://repo.mongodb.org/yum/redhat/10/mongodb-org/8.0/x86_64/repodata/repomd.xml | head -1
```

> 저장소 목록 파일을 요청해 본다

```bash
# 패키지 서명 확인용 GPG 키에 접속되는지 확인한다
[root@db2 ~]# curl -sI https://pgp.mongodb.com/server-8.0.asc | head -1
# SELinux 가 MongoDB 에 허용한 포트를 확인한다
[root@db2 ~]# semanage port -l | grep -E '^(mysqld|mongod)_port_t'
```

> 27017 이 들어 있어야 한다

### 2) 저장소 등록

```bash
# MongoDB 8.0 저장소 파일 /etc/yum.repos.d/mongodb-org-8.0.repo 를 만든다
[root@db2 ~]# cat > /etc/yum.repos.d/mongodb-org-8.0.repo << 'EOF'
  > [mongodb-org-8.0]
  > name=MongoDB Repository
  > baseurl=https://repo.mongodb.org/yum/redhat/10/mongodb-org/8.0/x86_64/
  > gpgcheck=1
  > enabled=1
  > gpgkey=https://pgp.mongodb.com/server-8.0.asc
  > EOF
```

> 공식 문서의 RHEL 10용 내용이다

```bash
# 만든 파일 내용을 확인한다
[root@db2 ~]# cat /etc/yum.repos.d/mongodb-org-8.0.repo
# 새 저장소의 패키지 목록을 받아 온다
[root@db2 ~]# dnf makecache --repo mongodb-org-8.0
# 저장소가 켜져 있는지 확인한다
[root@db2 ~]# dnf repolist | grep -i mongo
# 설치될 MongoDB 버전을 확인한다
[root@db2 ~]# dnf info mongodb-org | grep -E '^(Name|Version|Release|Repository)'
```

> 설치는 아직 하지 않는다

### 3) 설치

```bash
# MongoDB 8.0 을 설치한다
[root@db2 ~]# dnf -y install mongodb-org
```

> 서버, mongosh, 도구 묶음이 함께 들어온다

```bash
# 설치된 MongoDB 관련 패키지 목록을 확인한다
[root@db2 ~]# rpm -qa | grep -iE 'mongo' | sort
# 가져온 MongoDB 서명 키를 확인한다
[root@db2 ~]# rpm -qa gpg-pubkey* --qf '%{NAME}-%{VERSION}-%{RELEASE}\t%{SUMMARY}\n' | grep-i mongo
# 서버 프로그램 버전을 확인한다
[root@db2 ~]# mongod --version | head -1
# 셸 프로그램 버전을 확인한다
[root@db2 ~]# mongosh --version
```

### 4) 서비스 시작 및 자동시작 설정

```bash
# 서비스가 아직 꺼져 있는지 확인한다
[root@db2 ~]# systemctl is-enabled mongod; systemctl is-active mongod
# 재부팅 후 자동 시작으로 등록하고 바로 실행한다
[root@db2 ~]# systemctl enable --now mongod
# 자동 시작 · 실행 상태를 다시 확인한다
[root@db2 ~]# systemctl is-enabled mongod; systemctl is-active mongod
# 서비스 상세 상태를 확인한다
[root@db2 ~]# systemctl status mongod --no-pager
```

> 실행 계정 · PID · 오류 여부를 본다

```bash
# 27017 이 어느 주소에서 연결을 기다리는지 확인한다
[root@db2 ~]# ss -tlnp | grep 27017
# 시작 과정에서 SELinux 가 막은 것이 있는지 확인한다
[root@db2 ~]# ausearch -m avc -ts recent -c mongod
```

> 아무것도 없어야 정상

### 5) 버전 및 상태 확인

```bash
# mongod 를 어떤 계정으로 실행 중인지 확인한다
[root@db2 ~]# ps -o user=,pid=,cmd= -C mongod
# 설정 파일에서 주석 · 빈 줄을 빼고 실제 설정만 본다
[root@db2 ~]# grep -vE '^\s*#|^\s*$' /etc/mongod.conf
# 데이터 · 로그 폴더의 소유자와 SELinux 이름표를 확인한다
[root@db2 ~]# ls -ldZ /var/lib/mongo /var/log/mongodb
# 로컬에서 접속해 서버 버전을 확인한다
[root@db2 ~]# mongosh --eval 'db.version()'
```

> 시작 경고가 있으면 함께 출력된다

```bash
# mongod 프로세스가 어떤 SELinux 영역에서 실행 중인지 확인한다
[root@db2 ~]# ps -eZ | grep mongod
# mongod 실행 파일의 SELinux 이름표를 확인한다
[root@db2 ~]# ls -Z /usr/bin/mongod
# 서버가 시작할 때 남긴 경고 메시지만 뽑아 본다
[root@db2 ~]# mongosh --quiet --eval 'db.adminCommand({getLog:"startupWarnings"}).log.forEach(l => print(JSON.parse(l).msg))'
# 시작 경고를 상세 내용(attr)까지 함께 출력한다
[root@db2 ~]# mongosh --quiet --eval 'db.adminCommand({getLog:"startupWarnings"}).log.forEach(l => { const j = JSON.parse(l); print(j.msg + "\n   → " + JSON.stringify(j.attr || {}))
})'
# 데이터 폴더가 있는 디스크의 파일시스템 종류를 확인한다
[root@db2 ~]# df -T /var/lib/mongo
# 현재 swappiness 값을 확인한다
[root@db2 ~]# sysctl vm.swappiness
# 현재 THP 관련 설정값을 확인한다
[root@db2 ~]# cat /sys/kernel/mm/transparent_hugepage/enabled /sys/kernel/mm/transparent_hugepage/defrag /sys/kernel/mm/transparent_hugepage/khugepaged/max_ptes_none
```

> [ ] 안이 지금 값이다

```bash
# 이 값들을 관리하는 tuned 프로필을 확인한다
[root@db2 ~]# tuned-adm active
```

> 설정을 바꿀 때 영향을 준다

### 6) 시작 경고처리(THP, swappiness)

```bash
# THP 설정용 서비스 파일 /etc/systemd/system/enable-transparent-huge-pages.service 를 만든다
[root@db2 ~]# cat > /etc/systemd/system/enable-transparent-huge-pages.service << 'EOF'
  > [Unit]
  > Description=Enable Transparent Hugepages (THP)
  > DefaultDependencies=no
  > After=sysinit.target local-fs.target
  > Before=mongod.service
  >
  > [Service]
  > Type=oneshot
  > ExecStart=/bin/sh -c 'echo always | tee /sys/kernel/mm/transparent_hugepage/enabled > /dev/null && echo defer+madvise | tee /sys/kernel/mm/transparent_hugepage/defrag > /dev/null&& echo 0 | tee /sys/kernel/mm/transparent_hugepage/khugepaged/max_ptes_none > /dev/null && echo 1 | tee /proc/sys/vm/overcommit_memory > /dev/null'
  >
  > [Install]
  > WantedBy=basic.target
  > EOF
```

> MongoDB 8.0 공식 문서 내용이고, mongod 보다 먼저 실행된다

```bash
# systemd 가 새 서비스 파일을 읽도록 다시 불러온다
[root@db2 ~]# systemctl daemon-reload
# 재부팅 후 자동 실행으로 등록하고 지금 한 번 실행한다
[root@db2 ~]# systemctl enable --now enable-transparent-huge-pages
# swappiness 를 1로 설정하는 파일을 만든다
[root@db2 ~]# echo 'vm.swappiness = 1' > /etc/sysctl.d/90-mongodb.conf
```

> 재부팅 후에도 유지된다

```bash
# sysctl 설정 파일 전체를 지금 다시 적용한다
[root@db2 ~]# sysctl --system | grep -E 'swappiness|90-mongodb'
# 바뀐 값을 확인한다
[root@db2 ~]# cat /sys/kernel/mm/transparent_hugepage/enabled /sys/kernel/mm/transparent_hugepage/defrag /sys/kernel/mm/transparent_hugepage/khugepaged/max_ptes_none /proc/sys/vm/overcommit_memory /proc/sys/vm/swappiness
```

> 순서: enabled / defrag / max_ptes_none / overcommit / swappiness

```bash
# mongod 를 재시작한다
[root@db2 ~]# systemctl restart mongod
```

> 경고는 mongod 가 시작할 때 검사하기 때문이다

```bash
# mongod 가 다시 정상 실행 중인지 확인한다
[root@db2 ~]# systemctl is-active mongod
# 시작 경고를 다시 확인한다
[root@db2 ~]# mongosh --quiet --eval 'db.adminCommand({getLog:"startupWarnings"}).log.forEach(l => print(JSON.parse(l).msg))'
# 재부팅한다
[root@db2 ~]# reboot
# 재부팅 후 다시 접속해서 서버 · 계정 · 위치를 확인한다
[root@db2 ~]# hostname; whoami; pwd
# 재부팅 후 값이 유지됐는지 확인한다
[root@db2 ~]# cat /sys/kernel/mm/transparent_hugepage/enabled /sys/kernel/mm/transparent_hugepage/defrag /sys/kernel/mm/transparent_hugepage/khugepaged/max_ptes_none /proc/sys/vm/overcommit_memory /proc/sys/vm/swappiness
```

> 순서: enabled / defrag / max_ptes_none / overcommit / swappiness

```bash
# THP 서비스가 부팅 때 성공적으로 실행됐는지 확인한다
[root@db2 ~]# systemctl show enable-transparent-huge-pages -p Result -p ExecMainStatus
# tuned 프로필이 그대로인지 확인한다
[root@db2 ~]# tuned-adm active
# mongod 가 자동으로 켜졌는지 확인한다
[root@db2 ~]# systemctl is-enabled mongod; systemctl is-active mongod
# 시작 경고가 두 줄만 남아 있는지 확인한다
[root@db2 ~]# mongosh --quiet --eval 'db.adminCommand({getLog:"startupWarnings"}).log.forEach(l => print(JSON.parse(l).msg))'
```

> 두 줄만 남으면 성공

## 4. MongoDB 계정 생성

- 계정 셋의 비밀번호는 명령에 적지 않고 passwordPrompt 입력 창과 -p 뒤 입력 창에서 직접 정한 비밀번호를 넣습니다.

### 1) 로컬 접속

```bash
# 로컬 mongod 에 접속되는지, 서버 버전을 확인한다
[root@db2 ~]# mongosh --quiet --eval 'db.version()'
# 지금 있는 DB 목록을 확인한다
[root@db2 ~]# mongosh --quiet --eval 'db.adminCommand({listDatabases: 1}).databases.map(d =>d.name)'
# admin DB 에 만들어진 계정이 있는지 확인한다
[root@db2 ~]# mongosh --quiet --eval 'db.getSiblingDB("admin").getUsers()'
# tourdb 에 만들어진 계정이 있는지 확인한다
[root@db2 ~]# mongosh --quiet --eval 'db.getSiblingDB("tourdb").getUsers()'
# 인증이 아직 꺼져 있는지 설정 파일에서 확인한다
[root@db2 ~]# grep -A1 '^security' /etc/mongod.conf
```

> 아무것도 안 나와야 정상

### 2) 관리용 계정 생성(admin)

```bash
# mongosh 대화형으로 접속한다
[root@db2 ~]# mongosh
```

> 프롬프트가 test> 로 바뀐다

```bash
# 관리자 계정을 둘 admin DB 로 이동한다
test> use admin
```

> 프롬프트가 admin> 으로 바뀐다

```bash
# root 역할을 가진 관리자 계정을 만든다
admin> db.createUser({ user: "root", pwd: passwordPrompt(), roles: [ { role: "root", db: "admin" } ] })
```

> 입력 창에 직접 정한 비밀번호를 넣는다

```bash
# 만든 계정의 이름 · DB · 권한을 확인한다
admin> db.getUser("root")
# mongosh 를 종료한다
admin> exit
# root 계정으로 로그인해서, 누구로 인증됐는지 확인한다
[root@db2 ~]# mongosh -u root -p --authenticationDatabase admin --quiet --eval 'db.runCommand({connectionStatus: 1}).authInfo.authenticatedUsers'
```

### 3) 조회용 계정 생성(tour_reader)

```bash
# mongosh 대화형으로 접속한다
[root@db2 ~]# mongosh
# Backend 계정을 둘 tourdb 로 이동한다
test> use tourdb
```

> 프롬프트가 tourdb> 로 바뀐다

```bash
# tourdb 를 읽기만 할 수 있는 Backend 용 계정을 만든다
tourdb> db.createUser({ user: "tour_reader", pwd: passwordPrompt(), roles: [ { role: "read",db: "tourdb" } ] })
```

> 입력 창에 직접 정한 비밀번호를 넣는다

```bash
# 만든 계정의 이름 · DB · 권한을 확인한다
tourdb> db.getUser("tour_reader")
# mongosh 를 종료한다
tourdb> exit
# tour_reader 계정으로 로그인해서, 누구로 인증됐는지 확인한다
[root@db2 ~]# mongosh -u tour_reader -p --authenticationDatabase tourdb --quiet --eval 'db.runCommand({connectionStatus: 1}).authInfo.authenticatedUsers'
# 이 계정이 가진 권한을 확인한다
[root@db2 ~]# mongosh -u tour_reader -p --authenticationDatabase tourdb --quiet --eval 'db.runCommand({connectionStatus: 1}).authInfo.authenticatedUserRoles'
```

### 4) 수집 및 정제용 계정 생성(tour_writer)

```bash
# mongosh 대화형으로 접속한다
[root@db2 ~]# mongosh
# 수집 계정을 둘 tourdb 로 이동한다
test> use tourdb
# tourdb 읽기 · 쓰기 계정을 만든다
tourdb> db.createUser({ user: "tour_writer", pwd: passwordPrompt(), roles: [ { role: "readWrite", db: "tourdb" } ], authenticationRestrictions: [ { clientSource: [ "127.0.0.1" ] } ] })
```

> DB2 자신(127.0.0.1)에서만 로그인을 허용한다. 입력 창에 직접 정한 비밀번호를 넣는다

```bash
# 만든 계정의 이름 · DB · 권한 · 접속 제한을 확인한다
tourdb> db.getUser("tour_writer", { showAuthenticationRestrictions: true })
# mongosh 를 종료한다
tourdb> exit
# 127.0.0.1 로 접속해서 tour_writer 로그인을 확인한다
[root@db2 ~]# mongosh --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb --quiet --eval 'db.runCommand({connectionStatus: 1}).authInfo.authenticatedUserRoles'
```

> 허용돼야 한다

### 5) 계정 목록 확인

```bash
# 전체 계정을 한 줄씩 본다: 계정ID / 권한 / 접속 제한
[root@db2 ~]# mongosh --quiet --eval 'db.getSiblingDB("admin").system.users.find().forEach(u=> print(u._id.padEnd(22), JSON.stringify(u.roles), JSON.stringify(u.authenticationRestrictions || [])))'
# 계정 개수를 확인한다
[root@db2 ~]# mongosh --quiet --eval 'db.getSiblingDB("admin").system.users.countDocuments
()'
```

## 5. 외부 접속 및 인증 설정

### 1) mongod.conf 백업

```bash
# MongoDB 설정 백업 폴더를 만든다
[root@db2 ~]# mkdir -p /root/backup/mongodb
```

> /root/backup 규칙이다

```bash
# 원본 설정 파일을 백업한다
[root@db2 ~]# cp -p /etc/mongod.conf /root/backup/mongodb/mongod.conf.orig
```

> 권한 · 시간을 유지한다

```bash
# 백업 파일이 생겼는지, 권한 · 크기가 원본과 같은지 확인한다
[root@db2 ~]# ls -l /etc/mongod.conf /root/backup/mongodb/mongod.conf.orig
# 원본과 백업 내용이 똑같은지 확인한다
[root@db2 ~]# diff /etc/mongod.conf /root/backup/mongodb/mongod.conf.orig
```

> 아무것도 안 나와야 정상

### 2) bindIp 수정

```bash
# 바꾸기 전 net 부분을 줄 번호와 함께 확인한다
[root@db2 ~]# grep -n -A2 '^net:' /etc/mongod.conf
# bindIp 줄을 "127.0.0.1,10.10.56.103" 으로 바꾼다
[root@db2 ~]# sed -i 's/^\(\s*\)bindIp: 127\.0\.0\.1.*/\1bindIp: 127.0.0.1,10.10.56.103/'/etc/mongod.conf
```

> 앞 공백은 그대로 유지된다

```bash
# 바꾼 뒤 net 부분을 확인한다
[root@db2 ~]# grep -n -A2 '^net:' /etc/mongod.conf
# 원본과 비교해서 bindIp 한 줄만 바뀌었는지 확인한다
[root@db2 ~]# diff /root/backup/mongodb/mongod.conf.orig /etc/mongod.conf
```

### 3) 인증 켜기

```bash
# security 가 들어간 줄을 확인한다
[root@db2 ~]# grep -n 'security' /etc/mongod.conf
```

> #security: 처럼 주석만 있어야 정상

```bash
# /etc/mongod.conf 끝에 인증 설정을 추가한다
[root@db2 ~]# cat >> /etc/mongod.conf << 'EOF'
  >
  > security:
  >   authorization: enabled
  > EOF
```

> security 는 맨 앞, authorization 은 공백 2칸

```bash
# 추가한 부분을 확인한다
[root@db2 ~]# grep -n -A1 '^security:' /etc/mongod.conf
# 원본과 비교해서 바뀐 곳이 bindIp 한 줄 + security 추가뿐인지 확인한다
[root@db2 ~]# diff /root/backup/mongodb/mongod.conf.orig /etc/mongod.conf
# YAML 문법이 맞는지 미리 확인한다
[root@db2 ~]# python3 -c "import yaml; print(yaml.safe_load(open('/etc/mongod.conf')))"
```

> 설정 내용이 파이썬 사전 형태로 출력되면 성공

### 4) 재시작 및 포트 확인

```bash
# 바뀐 설정으로 mongod 를 재시작한다
[root@db2 ~]# systemctl restart mongod
# 정상 실행 중인지 확인한다
[root@db2 ~]# systemctl is-active mongod
# 27017 이 어느 주소에서 대기하는지 확인한다
[root@db2 ~]# ss -tlnp | grep 27017
```

> 127.0.0.1 과 10.10.56.103 두 줄이면 성공

```bash
# 재시작 과정에서 SELinux 가 막은 것이 있는지 확인한다
[root@db2 ~]# ausearch -m avc -ts recent -c mongod
# mongod 가 네트워크 준비 후에 시작되도록 되어 있는지 확인한다
[root@db2 ~]# systemctl show mongod -p After -p Wants | tr ' ' '\n' | grep -i network
# root 로 로그인해서 시작 경고를 확인한다
[root@db2 ~]# mongosh -u root -p --authenticationDatabase admin --quiet --eval 'db.adminCommand({getLog:"startupWarnings"}).log.forEach(l => print(JSON.parse(l).msg))'
```

> Access control 경고가 사라져야 한다

### 5) 인증 동작 확인

```bash
# ① 계정 없이 접속해서 tourdb 를 조회한다
[root@db2 ~]# mongosh --quiet --eval 'db.getSiblingDB("tourdb").getCollectionNames()'
```

> 거부돼야 한다

```bash
# ② root 로 로그인한다
[root@db2 ~]# mongosh -u root -p --authenticationDatabase admin --quiet --eval 'db.runCommand({connectionStatus: 1}).authInfo.authenticatedUsers'
```

> 성공해야 한다

```bash
# ③-1 tour_reader 로 tourdb 를 읽는다
[root@db2 ~]# mongosh -u tour_reader -p --authenticationDatabase tourdb --quiet --eval 'db.getSiblingDB("tourdb").getCollectionNames()'
```

> 성공해야 한다. 아직 컬렉션이 없어서 빈 목록이 나온다

```bash
# ③-2 tour_reader 로 tourdb 에 쓴다
[root@db2 ~]# mongosh -u tour_reader -p --authenticationDatabase tourdb --quiet --eval 'db.getSiblingDB("tourdb").auth_test.insertOne({ t: 1 })'
```

> 거부돼야 한다

```bash
# ④ tour_writer 로 127.0.0.1 에서 로그인한다
[root@db2 ~]# mongosh --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb --quiet --eval 'db.runCommand({connectionStatus: 1}).authInfo.authenticatedUsers'
```

> 성공해야 한다

```bash
# ⑤ tour_writer 로 10.10.56.103 에서 로그인한다
[root@db2 ~]# mongosh --host 10.10.56.103 -u tour_writer -p --authenticationDatabase tourdb --quiet --eval 'db.runCommand({connectionStatus: 1}).authInfo.authenticatedUsers'
```

> 접속 제한 때문에 거부돼야 한다

```bash
# 재부팅한다
[root@db2 ~]# reboot
# 재부팅 후 다시 접속해서 서버 · 계정 · 위치를 확인한다
[root@db2 ~]# hostname; whoami; pwd
# mongod 가 자동으로 켜졌는지 확인한다
[root@db2 ~]# systemctl is-active mongod
# 부팅 때도 두 주소에서 대기하는지 확인한다
[root@db2 ~]# ss -tlnp | grep 27017
```

## 6. Python

- 수집 스크립트를 돌릴 전용 계정(tourcollect)과 작업 폴더(/opt/tour-collector), venv 를 만듭니다.
- 2)부터는 작업 폴더 안에서 입력하므로 프롬프트를 [root@db2 tour-collector]# 로 적었습니다.

### 1) Python 확인 및 실행 계정 작업 폴더 생성

```bash
# 지금 어느 서버 · 계정 · 위치인지 확인한다
[root@db2 ~]# hostname; whoami; pwd
# OS 기본 Python 버전을 확인한다
[root@db2 ~]# python3 --version
# venv 를 만들 수 있는지 확인한다
[root@db2 ~]# python3 -c "import venv, ensurepip; print('venv OK')"
```

> venv · pip 설치 기능이 있으면 venv OK 가 나온다

```bash
# tourcollect 계정이 이미 있는지 확인한다
[root@db2 ~]# getent passwd tourcollect || echo "tourcollect 없음"
```

> 없어야 정상

```bash
# 작업 폴더가 이미 있는지 확인한다
[root@db2 ~]# ls -ld /opt/tour-collector 2>&1
```

> 없어야 정상

```bash
# 수집 실행용 시스템 계정을 만든다
[root@db2 ~]# useradd -r -d /opt/tour-collector -s /sbin/nologin -c "Tour data collector" tourcollect
```

> 로그인 불가, 홈은 /opt/tour-collector

```bash
# 작업 폴더를 만든다
[root@db2 ~]# mkdir -p /opt/tour-collector
# 폴더 소유자를 tourcollect 로 바꾼다
[root@db2 ~]# chown tourcollect:tourcollect /opt/tour-collector
# 폴더 권한을 750 으로 맞춘다
[root@db2 ~]# chmod 750 /opt/tour-collector
```

> 소유자만 쓰고, 그룹은 읽기만, 다른 사람은 못 들어온다

```bash
# 만든 계정 정보를 확인한다
[root@db2 ~]# getent passwd tourcollect; id tourcollect
# 폴더 소유자 · 권한을 확인한다
[root@db2 ~]# ls -ld /opt/tour-collector
```

### 2) venv 생성

```bash
# 작업 폴더로 이동한다
[root@db2 ~]# cd /opt/tour-collector
# 지금 어느 서버 · 계정 · 위치인지 확인한다
[root@db2 tour-collector]# hostname; whoami; pwd
# venv 를 만든다
[root@db2 tour-collector]# python3 -m venv venv
```

> OS 기본 Python 3.12 로 만든다

```bash
# venv 안의 pip 를 최신으로 올린다
[root@db2 tour-collector]# venv/bin/python -m pip install --upgrade pip
# 폴더 전체 소유자를 tourcollect 로 넘긴다
[root@db2 tour-collector]# chown -R tourcollect:tourcollect /opt/tour-collector
```

> root 가 만든 venv 도 포함된다

```bash
# venv 폴더 소유자를 확인한다
[root@db2 tour-collector]# ls -ld venv
# venv 의 Python · pip 버전을 확인한다
[root@db2 tour-collector]# venv/bin/python --version; venv/bin/pip --version
# tourcollect 계정이 venv Python 을 실제로 실행할 수 있는지 확인한다
[root@db2 tour-collector]# sudo -u tourcollect /opt/tour-collector/venv/bin/python -c "import sys; print(sys.prefix)"
```

### 3) requests·pymongo 설치

```bash
# 이미 설치된 패키지를 확인한다
[root@db2 tour-collector]# venv/bin/pip list
```

> pip 하나만 있어야 정상

```bash
# 수집 · 정제에 필요한 패키지를 설치한다
[root@db2 tour-collector]# venv/bin/pip install requests pymongo python-dotenv
# 설치된 패키지끼리 충돌이 없는지 확인한다
[root@db2 tour-collector]# venv/bin/pip check
# 설치한 패키지와 버전을 requirements.txt 로 기록한다
[root@db2 tour-collector]# venv/bin/pip freeze > requirements.txt
# 새로 생긴 파일까지 소유자를 tourcollect 로 맞춘다
[root@db2 tour-collector]# chown -R tourcollect:tourcollect /opt/tour-collector
# 기록된 패키지 목록을 확인한다
[root@db2 tour-collector]# cat requirements.txt
# tourcollect 계정으로 세 패키지를 실제로 불러올 수 있는지, 버전을 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python -c "import requests, pymongo,dotenv; from importlib.metadata import version; print('requests', requests.__version__, '/ pymongo', pymongo.version, '/ python-dotenv', version('python-dotenv'))"
```

### 4) .env 작성

```bash
# .env 가 이미 있는지 확인한다
[root@db2 tour-collector]# ls -l .env 2>&1
```

> 없어야 정상

```bash
# 수집 · 정제용 환경변수 파일 /opt/tour-collector/.env 를 만든다
[root@db2 tour-collector]# cat > .env << 'EOF'
  > # MongoDB (DB2 로컬 접속 — tour_writer는 127.0.0.1에서만 로그인 가능)
  > MONGO_HOST=127.0.0.1
  > MONGO_PORT=27017
  > MONGO_USER=tour_writer
  > MONGO_PASSWORD="직접 정한 비밀번호"
  > MONGO_DB=tourdb
  > MONGO_AUTH_SOURCE=tourdb
  >
  > # 한국관광공사 API (7장에서 서비스키 발급 후 채움)
  > TOUR_API_KEY=
  > EOF
```

> 비밀번호에 # 이 들어가면 큰따옴표로 감싼다. TOUR_API_KEY 는 7장 · 68쪽에서 채운다

```bash
# git 에 올리지 않을 파일 목록 .gitignore 를 만든다
[root@db2 tour-collector]# cat > .gitignore << 'EOF'
  > venv/
  > .env
  > logs/
  > __pycache__/
  > *.pyc
  > EOF
```

> Backend 와 같은 내용이다

```bash
# 새 파일들 소유자를 tourcollect 로 맞춘다
[root@db2 tour-collector]# chown -R tourcollect:tourcollect /opt/tour-collector
# .env 는 소유자만 읽고 쓸 수 있게 잠근다
[root@db2 tour-collector]# chmod 600 .env
# 파일 권한 · 소유자를 확인한다
[root@db2 tour-collector]# ls -l .env .gitignore requirements.txt
# tourcollect 계정으로 .env 를 읽고, 그 값으로 MongoDB 에 실제 로그인되는지 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > from dotenv import dotenv_values
  > from pymongo import MongoClient
  > c = dotenv_values(".env")
  > print({k: ("***" if k in ("MONGO_PASSWORD", "TOUR_API_KEY") and v else v) for k, v in c.items()})
  > client = MongoClient(host=c["MONGO_HOST"], port=int(c["MONGO_PORT"]), username=c["MONGO_USER"], password=c["MONGO_PASSWORD"], authSource=c["MONGO_AUTH_SOURCE"], serverSelectionTimeoutMS=3000)
  > info = client[c["MONGO_DB"]].command("connectionStatus")["authInfo"]
  > print(info["authenticatedUsers"], info["authenticatedUserRoles"])
  > client.close()
  > EOF
```

> 비밀 값은 *** 로 가려져 나온다. 인증된 계정과 권한이 출력되면 성공

## 7. API 준비

- 한국관광공사 API 인증키를 발급받아 .env 에 넣고, 관광지 · 축제 · 집중률 API 가 응답하는지 확인합니다.
- 키는 화면 · 로그 어디에도 출력하지 않습니다.

### 1) KEY 발급

### 2) KEY 저장

```bash
# (DB2 에 접속돼 있지 않다면) Backend 에서 DB2 로 접속한다
[root@backend ~]# ssh root@10.10.56.103
```

> 접속 뒤 프롬프트가 db2 인지 확인한다

```bash
# 작업 폴더로 이동한다
[root@db2 ~]# cd /opt/tour-collector
# 지금 어느 서버 · 계정 · 위치인지 확인한다
[root@db2 tour-collector]# hostname; whoami; pwd
# 바꾸기 전 .env 원본을 백업한다
[root@db2 tour-collector]# mkdir -p /root/backup/tour-collector && cp -p .env /root/backup/tour-collector/env.before-apikey
```

> 규칙: 설정을 바꾸기 전에 백업한다

```bash
# 인증키를 화면에 보이지 않게 입력받는다
[root@db2 tour-collector]# read -rsp '인증키 붙여넣기: ' K; echo
```

> 발급받은 API 키를 그대로 붙여 넣고 Enter 를 누른다

```bash
# Encoding 형태면 원래 글자로 바꾼 뒤, .env 의 TOUR_API_KEY= 줄에 큰따옴표로 저장한다
[root@db2 tour-collector]# K="$K" python3 - << 'EOF'
  > import os, re
  > from urllib.parse import unquote
  > key = os.environ["K"].strip()
  > if "%" in key:
  >     key = unquote(key)
  > path = "/opt/tour-collector/.env"
  > text = open(path, encoding="utf-8").read()
  > text = re.sub(r'^TOUR_API_KEY=.*$', 'TOUR_API_KEY="' + key + '"', text, flags=re.M)
  > open(path, "w", encoding="utf-8").write(text)
  > print("저장 완료")
  > EOF
```

> 저장 완료 가 나오면 성공

```bash
# 셸에 남은 키 변수를 지운다
[root@db2 tour-collector]# unset K
# .env 권한 · 소유자가 그대로인지 확인한다
[root@db2 tour-collector]# ls -l .env
```

> 600, tourcollect 이면 성공

```bash
# tourcollect 로 .env 를 읽어 키가 들어갔는지 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python -c "from dotenv import dotenv_values as d; k=d('.env')['TOUR_API_KEY'] or ''; print('길이', len(k), '/ % 남음', '%' in k,'/ 공백 포함', ' ' in k, '/ 끝이 ==', k.endswith('=='))"
```

> 값은 보여 주지 않고 길이 · 형태만 나온다

### 3) API 호출 확인

```bash
# tourcollect 계정 + venv 로 관광지 2건, 축제 2건을 요청해서 결과를 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > import requests
  > from dotenv import dotenv_values
  >
  > key = dotenv_values(".env")["TOUR_API_KEY"]
  > BASE = "https://apis.data.go.kr/B551011/KorService2"
  > common = {"serviceKey": key, "MobileOS": "ETC", "MobileApp": "TourCollector",
  >           "_type": "json", "numOfRows": 2, "pageNo": 1}
  > tests = [("관광지", "areaBasedList2", {"contentTypeId": 12}),
  >          ("축제", "searchFestival2", {"eventStartDate": "20240101"})]
  >
  > for label, op, extra in tests:
  >     try:
  >         r = requests.get(f"{BASE}/{op}", params={**common, **extra}, timeout=10)
  >     except requests.RequestException as e:
  >         print(f"== {label}: 연결 오류 {type(e).__name__}")
  >         continue
  >     print(f"== {label} ({op}) HTTP {r.status_code}")
  >     try:
  >         d = r.json()
  >     except ValueError:
  >         print("   JSON 아님:", r.text[:300].replace("\n", " "))
  >         continue
  >     h, b = d["response"]["header"], d["response"]["body"]
  >     print("   결과:", h.get("resultCode"), h.get("resultMsg"), "/ 전체 건수:", b.get("tot
  alCount"))
  >     items = b.get("items") or {}
  >     items = items.get("item", []) if isinstance(items, dict) else []
  >     for it in items:
  >         print("   -", it.get("title"), "|", it.get("addr1"), "|", it.get("eventstartdat
  e", ""), it.get("eventenddate", ""))
  >     if items:
  >         print("   필드:", ", ".join(sorted(items[0].keys())))
  > EOF
```

> 키는 출력하지 않는다. 키는 .env 에서 읽어 serviceKey 로 넘긴다

### 4) 응답 필드 정리

```bash
# 관광지 · 축제 목록 1건씩 전체 필드와, 그 관광지의 상세 정보를 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > import json, requests
  > from dotenv import dotenv_values
  >
  > key = dotenv_values(".env")["TOUR_API_KEY"]
  > BASE = "https://apis.data.go.kr/B551011/KorService2"
  > common = {"serviceKey": key, "MobileOS": "ETC", "MobileApp": "TourCollector", "_type":
  "json"}
  >
  > def call(op, **extra):
  >     try:
  >         r = requests.get(f"{BASE}/{op}", params={**common, **extra}, timeout=10)
  >     except requests.RequestException as e:
  >         print(f"== {op}: 연결 오류 {type(e).__name__}")
  >         return []
  >     try:
  >         d = r.json()
  >     except ValueError:
  >         print(f"== {op}: JSON 아님:", r.text[:300].replace("\n", " "))
  >         return []
  >     h = d["response"]["header"]
  >     items = d["response"]["body"].get("items") or {}
  >     items = items.get("item", []) if isinstance(items, dict) else []
  >     print(f"== {op}: {h.get('resultCode')} {h.get('resultMsg')} / {len(items)}건")
  >     return items
  >
  > place = call("areaBasedList2", contentTypeId=12, numOfRows=1, pageNo=1)
  > if place:
  >     print(json.dumps(place[0], ensure_ascii=False, indent=2))
  >
  > fest = call("searchFestival2", eventStartDate="20240101", numOfRows=1, pageNo=1)
  > if fest:
  >     print(json.dumps(fest[0], ensure_ascii=False, indent=2))
  >
  > if place:
  >     detail = call("detailCommon2", contentId=place[0]["contentid"])
  >     if detail:
  >         d0 = detail[0]
  >         if d0.get("overview"):
  >             d0["overview"] = d0["overview"][:120] + " …(이하 생략)"
  >         print(json.dumps(d0, ensure_ascii=False, indent=2))
  > EOF
```

> 키는 출력하지 않는다

### 5) 집중률 API 호출 확인

```bash
# tourcollect 계정 + venv 로 집중률 API 를 2가지 조건으로 호출한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > import json, requests
  > from dotenv import dotenv_values
  >
  > key = dotenv_values(".env")["TOUR_API_KEY"]
  > URL = "https://apis.data.go.kr/B551011/TatsCnctrRateService/tatsCnctrRatedList"
  > common = {"serviceKey": key, "MobileOS": "ETC", "MobileApp": "TourCollector",
  >           "_type": "json", "numOfRows": 2, "pageNo": 1}
  > tests = [("① 조건 없이", {}),
  >          ("② 지역 지정", {"areaCd": "11", "signguCd": "11110"})]
  >
  > for label, extra in tests:
  >     try:
  >         r = requests.get(URL, params={**common, **extra}, timeout=10)
  >     except requests.RequestException as e:
  >         print(f"== {label}: 연결 오류 {type(e).__name__}")
  >         continue
  >     print(f"== {label} HTTP {r.status_code}")
  >     try:
  >         d = r.json()
  >     except ValueError:
  >         print("   JSON 아님:", r.text[:300].replace("\n", " "))
  >         continue
  >     resp = d.get("response", d)
  >     h, b = resp.get("header", {}), resp.get("body", {})
  >     print("   결과:", h.get("resultCode"), h.get("resultMsg"), "/ 전체 건수:", b.get("tot
  alCount"))
  >     items = b.get("items") or {}
  >     items = items.get("item", []) if isinstance(items, dict) else []
  >     for it in items:
  >         print(json.dumps(it, ensure_ascii=False))
  >     if not items and not h:
  >         print("   응답 원문:", json.dumps(d, ensure_ascii=False)[:300])
  > EOF
```

> 키는 출력하지 않는다

### 6) 집중률 응답필드 정리

```bash
# 집중률 API 범위와, 시군구 코드표를 받을 수 있는지 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > import json, requests
  > from dotenv import dotenv_values
  >
  > key = dotenv_values(".env")["TOUR_API_KEY"]
  > common = {"serviceKey": key, "MobileOS": "ETC", "MobileApp": "TourCollector", "_type":
  "json", "pageNo": 1}
  > CNCTR = "https://apis.data.go.kr/B551011/TatsCnctrRateService/tatsCnctrRatedList"
  > LDONG = "https://apis.data.go.kr/B551011/KorService2/ldongCode2"
  >
  > def call(label, url, **extra):
  >     try:
  >         r = requests.get(url, params={**common, **extra}, timeout=10)
  >         d = r.json()
  >     except requests.RequestException as e:
  >         print(f"== {label}: 연결 오류 {type(e).__name__}"); return [], None
  >     except ValueError:
  >         print(f"== {label}: JSON 아님:", r.text[:300].replace("\n", " ")); return [], No
  ne
  >     resp = d.get("response")
  >     if not resp:
  >         print(f"== {label}: 오류", d.get("resultCode"), d.get("resultMsg")); return [],
  None
  >     h, b = resp["header"], resp["body"]
  >     items = b.get("items") or {}
  >     items = items.get("item", []) if isinstance(items, dict) else []
  >     print(f"== {label}: {h.get('resultCode')} {h.get('resultMsg')} / 전체 {b.get('totalC
  ount')}건, 받은 {len(items)}건")
  >     return items, b.get("totalCount")
  >
  > # ① 시도만 넣고 100건
  > items, total = call("① 서울 시도만", CNCTR, areaCd="11", numOfRows=100)
  > if items:
  >     days = sorted({i["baseYmd"] for i in items})
  >     print("   날짜:", days[0], "~", days[-1], f"({len(days)}일)")
  >     print("   관광지 수(100건 안):", len({i["tAtsNm"] for i in items}), "/ 시군구:", sort
  ed({i["signguNm"] for i in items}))
  >     rates = [float(i["cnctrRate"]) for i in items if i.get("cnctrRate") not in (None,
  "")]
  >     if rates:
  >         print("   집중률 범위:", min(rates), "~", max(rates))
  >
  > # ② 전남광주통합특별시 코드 12
  > items, total = call("② 시도 12 (전남광주통합)", CNCTR, areaCd="12", numOfRows=3)
  > for i in items:
  >     print(" ", json.dumps(i, ensure_ascii=False))
  >
  > # ③ TourAPI 법정동 시군구 코드표 (서울)
  > items, total = call("③ ldongCode2 서울 시군구", LDONG, lDongRegnCd="11", numOfRows=5)
  > for i in items:
  >     print(" ", json.dumps(i, ensure_ascii=False))
  > EOF
```

> 키는 출력하지 않는다

```bash
# 집중률: 종로구 전체 · 신안군을 확인하고, TourAPI 시도 코드표를 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > import json, requests
  > from dotenv import dotenv_values
  >
  > key = dotenv_values(".env")["TOUR_API_KEY"]
  > common = {"serviceKey": key, "MobileOS": "ETC", "MobileApp": "TourCollector", "_type":
  "json", "pageNo": 1}
  > CNCTR = "https://apis.data.go.kr/B551011/TatsCnctrRateService/tatsCnctrRatedList"
  > LDONG = "https://apis.data.go.kr/B551011/KorService2/ldongCode2"
  >
  > def call(label, url, **extra):
  >     try:
  >         r = requests.get(url, params={**common, **extra}, timeout=15)
  >         d = r.json()
  >     except requests.RequestException as e:
  >         print(f"== {label}: 연결 오류 {type(e).__name__}"); return []
  >     except ValueError:
  >         print(f"== {label}: JSON 아님:", r.text[:300].replace("\n", " ")); return []
  >     resp = d.get("response")
  >     if not resp:
  >         print(f"== {label}: 오류", d.get("resultCode"), d.get("resultMsg")); return []
  >     h, b = resp["header"], resp["body"]
  >     items = b.get("items") or {}
  >     items = items.get("item", []) if isinstance(items, dict) else []
  >     print(f"== {label}: {h.get('resultCode')} {h.get('resultMsg')} / 전체 {b.get('totalC
  ount')}건, 받은 {len(items)}건")
  >     return items
  >
  > def summary(items):
  >     if not items:
  >         return
  >     days = sorted({i["baseYmd"] for i in items})
  >     names = {i["tAtsNm"] for i in items}
  >     rates = [float(i["cnctrRate"]) for i in items if i.get("cnctrRate") not in (None,
  "")]
  >     print("   날짜:", days[0], "~", days[-1], f"({len(days)}일) / 관광지 {len(names)}곳")
  >     if rates:
  >         print("   집중률 범위:", min(rates), "~", max(rates))
  >     print("   예시 이름:", sorted(names)[:5])
  >
  > # ① 종로구 1,000건 한 번에
  > summary(call("① 서울 종로구", CNCTR, areaCd="11", signguCd="11110", numOfRows=1000))
  >
  > # ② 전남광주통합특별시 신안군
  > items = call("② 신안군 (12/12870)", CNCTR, areaCd="12", signguCd="12870", numOfRows=100)
  > summary(items)
  >
  > # ③ TourAPI 법정동 시도 코드표 (조건 없이)
  > items = call("③ ldongCode2 시도 목록", LDONG, numOfRows=50)
  > print(" ", ", ".join(f"{i['code']} {i['name']}" for i in items))
  > EOF
```

> 키는 출력하지 않는다

## 8. 수집 스크립트

- /opt/tour-collector 에 파일 셋을 만듭니다.
- tourapi.py(API 요청), rawdb.py(MongoDB 원본 저장), collect.py(수집 실행)입니다.
- 모두 tourcollect 계정과 venv 로 실행합니다.

### 1) 수집 대상 정하기

### 2) 공통 요청 함수

- tourapi.py 는 100줄 안팎이라 전문 대신 구성을 적습니다.
- 하는 일: 한국관광공사 API 를 부르는 공통 함수 파일입니다. 키는 .env 에서만 읽고 로그 · 오류에 남기지 않습니다.
- 연결 오류는 최대 3번 다시 시도하고, 요청 사이에 0.3초 쉽니다.
- 기능(op)별 하루 사용량을 state/usage_YYYYMMDD.json 에 세고 980번이면 멈춥니다(기능마다 하루1,000건 한도에 여유를 둠).
- 로그는 logs/collect.log 에 남깁니다.

```text
이름                           한 줄 풀이
BASES                        서비스 주소 둘: kor = KorService2, cnctr = TatsCnctrRateService
SAFE_LIMIT · SLEEP_SEC · RE 980번 · 0.3초 · 3번 · 15초
TRY · TIMEOUT
ApiError                     API 가 오류 코드를 돌려줌 (다시 시도해도 같은 결과)
LimitReached                 오늘 이 기능의 사용량이 한도에 닿음 → 내일 이어서
usage(op)                    오늘 사용량. op 를 주면 그 기능 숫자, 안 주면 전체 사전
_usage_file · _add_usage(o   오늘 날짜의 사용량 파일 경로 · 사용량 1 올리기
p)
call(service, op, **params) API 1번 호출 → (items 목록, 전체 건수). resultCode 가 0000 이 아니면 ApiError, 결과가 1건이면 목록으로 바꿔 줌
```

```bash
# (DB2 에 접속돼 있지 않다면) Backend 에서 DB2 로 접속한다
[root@backend ~]# ssh root@10.10.56.103
```

> 접속 뒤 프롬프트가 db2 인지 확인한다

```bash
# 작업 폴더로 이동한다
[root@db2 ~]# cd /opt/tour-collector
# 지금 어느 서버 · 계정 · 위치인지 확인한다
[root@db2 tour-collector]# hostname; whoami; pwd
# 공통 요청 함수 파일 /opt/tour-collector/tourapi.py 를 만든다
[root@db2 tour-collector]# cat > tourapi.py << 'EOF'
  > (본문은 위 표의 구성)
  > EOF
# 문법 오류가 없는지 확인한다
[root@db2 tour-collector]# venv/bin/python -m py_compile tourapi.py && echo "문법 OK"
```

> 실행은 하지 않고 검사만 한다. 문법 OK 가 나오면 성공

```bash
# 새 파일들 소유자를 tourcollect 로 맞춘다
[root@db2 tour-collector]# chown -R tourcollect:tourcollect /opt/tour-collector
# tourcollect 로 함수를 불러 코드표를 1번 호출해서 동작을 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python -c "import tourapi as t; items, total = t.call('kor', 'ldongCode2', numOfRows=50, pageNo=1); print('전체', total, '/ 첫 항목', items[0]); print('오늘 사용량', t.usage())"
```

> 트래픽 1건을 쓴다

```bash
# 새로 생긴 폴더 · 파일을 확인한다
[root@db2 tour-collector]# ls -la /opt/tour-collector /opt/tour-collector/state /opt/tour-collector/logs
```

> state, logs 가 tourcollect 소유로 생겼으면 성공

```bash
# 로그를 확인한다
[root@db2 tour-collector]# tail -n 3 logs/collect.log
# 로그에 키가 남지 않았는지 확인한다
[root@db2 tour-collector]# grep -c -i 'serviceKey' logs/collect.log
```

> 0 이어야 정상

### 3) 페이지네이션

```bash
# tourapi.py 끝에 페이지네이션 함수를 덧붙인다
[root@db2 tour-collector]# cat >> tourapi.py << 'EOF'
  >
  >
  > def fetch_all(service, op, rows=1000, **params):
  >     """전체 건수를 보고 pageNo를 넘기며 끝까지 받음 → 쪽마다 (쪽 번호, items, 전체 건수)"""
  >     page = 1
  >     while True:
  >         items, total = call(service, op, numOfRows=rows, pageNo=page, **params)
  >         yield page, items, total
  >         if not items or page * rows >= total:
  >             break
  >         page += 1
  > EOF
# 문법 오류가 없는지 확인한다
[root@db2 tour-collector]# venv/bin/python -m py_compile tourapi.py && echo "문법 OK"
# 바뀐 파일 소유자를 tourcollect 로 맞춘다
[root@db2 tour-collector]# chown -R tourcollect:tourcollect /opt/tour-collector
# 서울 시군구 25건을 10건씩 받아서 쪽이 3개로 나뉘는지 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > import tourapi as t
  > got = []
  > for page, items, total in t.fetch_all("kor", "ldongCode2", rows=10, lDongRegnCd="11"):
  >     print(f"{page}쪽: {len(items)}건 (전체 {total})")
  >     got += items
  > print("합계", len(got), "/ 중복 없는 코드", len({i['code'] for i in got}))
  > print("마지막 3개:", [f"{i['code']} {i['name']}" for i in got[-3:]])
  > print("오늘 사용량", t.usage())
  > EOF
```

> 트래픽 3건을 쓴다. 쪽이 3개로 나뉘면 성공

### 4) 원본(raw) 저장

```bash
# MongoDB 원본 저장 함수 파일 /opt/tour-collector/rawdb.py 를 만든다
[root@db2 tour-collector]# cat > rawdb.py << 'EOF'
  > """MongoDB 원본(raw) 저장 함수 (DB2 수집용)
  > - .env의 tour_writer로 127.0.0.1에 접속
  > - API 항목은 손대지 않고 저장, 같은 _id는 덮어씀(upsert) → 다시 받아도 중복 없음
  > - 수집 정보는 _로 시작하는 필드에 따로: _op, _params, _collected_at
  > """
  > from datetime import datetime, timezone
  > from functools import lru_cache
  > from pathlib import Path
  >
  > from dotenv import dotenv_values
  > from pymongo import MongoClient, ReplaceOne
  >
  > BASE_DIR = Path(__file__).resolve().parent
  > ENV = dotenv_values(BASE_DIR / ".env")
  >
  >
  > @lru_cache
  > def get_db():
  >     client = MongoClient(host=ENV["MONGO_HOST"], port=int(ENV["MONGO_PORT"]),
  >                          username=ENV["MONGO_USER"], password=ENV["MONGO_PASSWORD"],
  >                          authSource=ENV["MONGO_AUTH_SOURCE"],
  >                          serverSelectionTimeoutMS=5000, tz_aware=True)
  >     return client[ENV["MONGO_DB"]]
  >
  >
  > def save_raw(coll, items, key, op, params=None):
  >     """items를 coll에 저장. key(항목) → _id. 돌려줌: (새로 넣은 수, 덮어쓴 수)"""
  >     if not items:
  >         return 0, 0
  >     now = datetime.now(timezone.utc)
  >     ops = []
  >     for it in items:
  >         doc = dict(it)
  >         doc["_id"] = key(it)
  >         doc["_op"] = op
  >         doc["_params"] = params or {}
  >         doc["_collected_at"] = now
  >         ops.append(ReplaceOne({"_id": doc["_id"]}, doc, upsert=True))
  >     r = get_db()[coll].bulk_write(ops, ordered=False)
  >     return r.upserted_count, r.matched_count
  > EOF
# 문법 오류가 없는지 확인한다
[root@db2 tour-collector]# venv/bin/python -m py_compile rawdb.py && echo "문법 OK"
# 새 파일 소유자를 tourcollect 로 맞춘다
[root@db2 tour-collector]# chown -R tourcollect:tourcollect /opt/tour-collector
# 코드표를 두 번 저장해서 중복이 생기지 않는지 확인한다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > import tourapi as t, rawdb as r
  > db = r.get_db()
  > for run in (1, 2):
  >     sido, _ = t.call("kor", "ldongCode2", numOfRows=50, pageNo=1)
  >     a = r.save_raw("raw_ldong_codes", sido, key=lambda i: i["code"], op="ldongCode2")
  >     gu, _ = t.call("kor", "ldongCode2", numOfRows=50, pageNo=1, lDongRegnCd="11")
  >     b = r.save_raw("raw_ldong_codes", gu, key=lambda i: "11-" + i["code"],
  >                    op="ldongCode2", params={"lDongRegnCd": "11"})
  >     print(f"{run}번째: 시도 (새로, 덮어씀) {a} / 서울 시군구 {b} / 컬렉션 건수 {db.raw_ldon
  g_codes.count_documents({})}")
  > print("예시 문서:", db.raw_ldong_codes.find_one({"_id": "11-110"}))
  > print("컬렉션 목록:", db.list_collection_names())
  > print("오늘 사용량", t.usage())
  > EOF
```

> 트래픽 4건을 쓴다. 두 번째에는 새로 넣은 수가 0 이고 컬렉션 건수가 그대로면 성공

### 5) 실행 및 건수 확인

- collect.py 는 120줄 안팎이라 전문 대신 구성을 적습니다.
- 하는 일: 수집 실행 스크립트입니다. 인자 하나(codes · places · festivals · congestion ·details)로 받을 대상을 고릅니다.
- 사용: sudo -u tourcollect venv/bin/python collect.py
<codes|places|festivals|congestion|details>

- FESTIVAL_FROM = 20240101 — DB1 축제 기준(종료일 2024-01-01 이후)과 맞춘 값입니다.
- 끝날 때마다 오늘 사용량을 출력합니다.

```text
인자 (함 받는 것                                                                          저장 컬렉
수)                                                                                  션
codes     법정동 시도 · 시군구 코드표 (ldongCode2)                                             raw_ldong_
                                                                                    codes
places    관광지 목록 (areaBasedList2, contentTypeId=12)                                 raw_places
festiva   축제 목록 (searchFestival2, eventStartDate=20240101 부터)                       raw_festiv
ls                                                                                  als
congest   시군구마다 집중률 30일 (tatsCnctrRatedList). codes 를 먼저 실행해야 함                     raw_conges
ion                                                                                 tion
details   상세(소개 글 · 홈페이지, detailCommon2)를 오늘 남은 한도만큼. 순서: 축제 → 혼잡도                  raw_detail
          있는 관광지 → 나머지 관광지, 이미 받은 것은 건너뜀                                            s
```

```bash
# 수집 실행 스크립트 /opt/tour-collector/collect.py 를 만든다
[root@db2 tour-collector]# cat > collect.py << 'EOF'
  > (본문은 위 표의 구성)
  > EOF
# 파일이 받은 내용과 같은지 확인한다
[root@db2 tour-collector]# md5sum collect.py
```

> 7a2ee532de3c215d7281f7d09997694a 이어야 한다

```bash
# 문법 오류가 없는지 확인한다
[root@db2 tour-collector]# venv/bin/python -m py_compile collect.py && echo "문법 OK"
# 새 파일 소유자를 tourcollect 로 맞춘다
[root@db2 tour-collector]# chown -R tourcollect:tourcollect /opt/tour-collector
# ① 법정동 코드표 전체를 받는다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python collect.py codes
# ② 관광지 목록 전체를 받는다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python collect.py places
# ③ 축제 목록 전체를 받는다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python collect.py festivals
# 전국 시군구 집중률 30일치를 받는다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python collect.py congestion
```

> 3~6분 걸린다

```bash
# 받은 혼잡도 요약을 본다: 관광지 수, 날짜 범위, 시도별 관광지 수
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > import rawdb as r
  > c = r.get_db().raw_congestion
  > places = c.aggregate([{"$group": {"_id": {"s": "$signguCd", "n": "$tAtsNm"}}}, {"$coun
  t": "n"}])
  > print("관광지 수:", next(places, {"n": 0})["n"])
  > print("날짜:", min(c.distinct("baseYmd")), "~", max(c.distinct("baseYmd")), f"({len(c.distinct('baseYmd'))}일)")
  > print("시도별 관광지 수:")
  > for d in c.aggregate([{"$group": {"_id": {"a": "$areaNm", "s": "$signguCd", "n": "$tAtsNm"}}},
  >                       {"$group": {"_id": "$_id.a", "n": {"$sum": 1}}}, {"$sort": {"n": -
  1}}]):
  >     print(f" {d['_id']}: {d['n']}")
  > EOF
# 오늘 남은 한도만큼 상세(소개 글 · 홈페이지)를 받는다
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python collect.py details
```

> 약 10분 걸린다

```bash
# 받은 상세 요약을 본다: 소개 글 · 홈페이지가 있는 건수, 축제 / 관광지 나눠서
[root@db2 tour-collector]# sudo -u tourcollect venv/bin/python - << 'EOF'
  > import rawdb as r
  > d = r.get_db().raw_details
  > for label, t in (("축제", "15"), ("관광지", "12")):
  >     n = d.count_documents({"contenttypeid": t})
  >     ov = d.count_documents({"contenttypeid": t, "overview": {"$nin": ["", None]}})
  >     hp = d.count_documents({"contenttypeid": t, "homepage": {"$nin": ["", None]}})
  >     print(f"{label}: {n}건 / 소개 글 있음 {ov} / 홈페이지 있음 {hp}")
  > EOF
```

## 9. 정제 및 저장

- 원본 컬렉션(raw_*)을 정제해 검색에 쓰는 컬렉션 3개(places · festivals · place_congestion)를 만듭니다.
- 정제 파일은 DB2 의 /opt/tour-collector/refine 에 두고 tour_writer 계정으로 실행합니다.

### 1) 필드 이름 확정

- 명령 없이 정하기만 하는 설계 단계입니다.
- 원본(raw_*)을 정제해서 만들 컬렉션의 필드 이름 · 형식 · 규칙을 먼저 정합니다.
- DB1(MariaDB) 정제 테이블과 같은 열 이름을 써서 Backend 가 DB1 · DB2 를 같은 모양으로 읽게 합니다.
- 실제 변환은 2)부터입니다.
- 결과물은 정제 계획 문서 3개입니다.
- 결정 사항

```text
항목       결정                                       이유
정제       places, festivals, place_congestion      DB1과 같은 이름 + 혼잡도
컬렉션
문서       _id = contentid                          $merge가 _id 기준이라 인덱스를 따로 만들 필요 없음
키                                                 (10-1은 확인만)
날짜       MongoDB 날짜형(Date)                        기간 검색이 정확하고 빠름, DB1도 DATE
형식
빈 값      "" → null                                원본은 빈 값을 ""로 줌
지역       sido·sigungu = 법정동 코드표 공식 이름, si         집중률 API와 같은 체계, DB1과 이름으로 연결
         do_code(2자리)·sigungu_code(5자리)
혼잡도      따로 place_congestion (B안)                 관광지 안에 넣으면 이름이 안 맞는 2,597곳(35%) 혼잡
위치                                                도가 버려짐, DB1 place_visitors와 같은 구조
```

- 정제 컬렉션 요약

```text
컬렉션             원본                                     필드 수             DB1과 관계
places          raw_places + raw_details + raw_ldong   21개              DB1 places 16열 중 10열 같은
                _codes                                                  이름
festivals       raw_festivals + raw_details            DB1 16열 + DB2    DB1 festivals 16열 전부 같은
                                                       추가               이름
place_congesti raw_congestion + places                 11개              DB1 place_visitors와 같은 모
on                                                                      양
```

- places 필드

```text
정제 필드                          원본 필드                                   규칙
_id                            contentid                               고유 키
name                           title                                   앞뒤 공백 제거
road_address                   addr1 + addr2                           빈 값 → null
jibun_address                  (없음)                                    항상 null
정제 필드                           원본 필드                                   규칙
sido, sigungu                   법정동 코드 → 코드표 이름                         예: 서울특별시 / 종로구
sido_code, sigungu_code         lDongRegnCd, 시도+lDongSignguCd           예: 11 / 11110
lat, lng                        mapy, mapx                              숫자, 국내 범위 밖 → null
description                     상세 overview                             HTML 태그 제거
homepage                        상세 homepage                             <a> 태그에서 주소만
manager                         (없음)                                    항상 null
manager_tel                     tel                                     빈 값 → null
category1~3                     lclsSystm1~3                            분류 코드 그대로
image, image_license            firstimage, cpyrhtDivCd                 대표 사진, 공공누리 유형
modified_at                     modifiedtime                            날짜형
refined_at                      (정제 시각)                                 $$NOW
```

- festivals 필드 (places와 다른 점)

```text
정제 필드                     원본 필드                               규칙
start_date, end_date      eventstartdate, eventenddate        날짜형, 종료 < 시작이면 종료 = 시작
base_year, base_month     시작일에서                               숫자
place                     (없음)                                null (목록에 개최 장소 없음)
기간                        —                                   종료일 ≥ 2024-01-01만 (DB1과 같음)
```

- place_congestion 필드

```text
정제 필드                         원본 필드              규칙
_id                           (만듦)               시군구코드|이름|날짜
sido, sigungu                 areaNm, signguNm   그대로
sido_code, sigungu_code       areaCd, signguCd   2자리 / 5자리
name                          tAtsNm             앞뒤 공백 제거
date                          baseYmd            날짜형, 오늘 이후만
rate                          cnctrRate          숫자 (0~100)
place_id                      (연결)               시군구 코드 + 이름이 같은 places._id, 없으면 null
forecast_at                   _collected_at      예측 받은 시각
refined_at                    (정제 시각)            $$NOW
```

- 버린 필드

```text
원본 필드                                                              이유
areacode, sigungucode, cat1~3                                      옛 체계, 새 자료는 빈 값
contenttypeid                                                      컬렉션으로 구분
firstimage2, mlevel, zipcode, createdtime                          검색·표시에 안 씀
progresstype, festivaltype (축제)                                    값이 쓸모 적거나 빈 값
```

- 6)에서 places · festivals · place_congestion 에 비교용 이름 name_key 필드가 더해집니다.

### 2) 날짜 및 좌표 변환

- 변환 함수 파일 lib.js 를 만들고, 저장 없이 미리보기(preview_92.js)로 변환 결과만 확인합니다.
- lib.js 는 mongosh 집계식을 만들어 돌려주는 공통 함수 모음이며 3) · 4)에서 load 로 불러 씁니다.
- 본문이 60줄을 넘어 전문은 싣지 않았습니다.
- nz : 앞뒤 공백 제거, 빈 값("") · 없음 → null
- num : 문자열 → 실수, min~max 범위 밖이거나 숫자가 아니면 null (위도 33~39, 경도 124~132)
- ymd : "YYYYMMDD" → 날짜 (날짜만 쓰는 필드는 UTC 0시로 저장)
- ymdhms : "YYYYMMDDHHMMSS"(한국 시각) → 날짜 · 시각
- clean : HTML 태그 제거 → 특수문자 바꾸기 → 공백 하나로, 빈 결과는 null
- url : 홈페이지 글에서 주소 하나만 뽑기
- placeBase : 관광지 · 축제 공통 필드 변환 ($project 에 넣음)
- festivalDates : 축제 시작 · 종료일을 날짜로
- festivalFix : 종료 < 시작이면 종료 = 시작, 시작일에서 연 · 월

```bash
# (DB2 에 접속돼 있지 않다면) Backend 에서 DB2 로 접속한다
[root@backend ~]# ssh root@10.10.56.103
# 정제 파일을 둘 폴더를 만들고 이동한다
[root@db2 ~]# mkdir -p /opt/tour-collector/refine && cd /opt/tour-collector/refine
# 지금 어느 서버 · 계정 · 위치인지 확인한다
[root@db2 ~]# hostname; whoami; pwd
# 변환 함수 파일 /opt/tour-collector/refine/lib.js 를 만든다
[root@db2 ~]# cat > lib.js << 'EOF'
  > (본문 생략 — 위 함수 목록)
  > EOF
# 미리보기 파일 /opt/tour-collector/refine/preview_92.js 를 만든다 (저장하지 않음)
[root@db2 ~]# cat > preview_92.js << 'EOF'
  > // 9-2 미리보기: 변환만 해 보고 저장하지 않음 ($merge 없음)
  > load("/opt/tour-collector/refine/lib.js");
  >
  > print("== ① 관광지 변환 3건 (가거도 포함)");
  > db.raw_places.aggregate([
  >   { $match: { _id: { $in: ["127480"] } } },
  >   { $unionWith: { coll: "raw_places", pipeline: [{ $sort: { _id: 1 } }, { $limit: 2 }] }
  },
  >   { $project: placeBase() },
  >   { $set: { _type_lat: { $type: "$lat" }, _type_modified: { $type: "$modified_at" } } }
  > ]).forEach(printjson);
  >
  > print("== ② 축제 날짜 변환 2건");
  > db.raw_festivals.aggregate([
  >   { $sort: { _id: 1 } }, { $limit: 2 },
  >   { $project: Object.assign({ name: nz("$title") }, festivalDates()) },
  >   festivalFix()
  > ]).forEach(printjson);
  >
  > print("== ③ 상세 소개 글·홈페이지 정리 (가거도)");
  > db.raw_details.aggregate([
  >   { $match: { _id: "127480" } },
  >   { $project: {
  >       overview_before: { $substrCP: ["$overview", 0, 80] },
  >       description: { $substrCP: [clean("$overview"), 0, 80] },
  >       has_tag_after: { $regexMatch: { input: { $ifNull: [clean("$overview"), ""] }, rege
  x: "<" } },
  >       homepage_before: "$homepage",
  >       homepage: url("$homepage") } }
  > ]).forEach(printjson);
  >
  > print("== ④ 전체 점검 (변환 결과가 null이 되는 건수)");
  > const p = db.raw_places.aggregate([
  >   { $project: placeBase() },
  >   { $group: { _id: null, 전체: { $sum: 1 },
  >       위도없음: { $sum: { $cond: [{ $eq: ["$lat", null] }, 1, 0] } },
  >       경도없음: { $sum: { $cond: [{ $eq: ["$lng", null] }, 1, 0] } },
  >       전화없음: { $sum: { $cond: [{ $eq: ["$manager_tel", null] }, 1, 0] } },
  >       수정일변환실패: { $sum: { $cond: [{ $eq: ["$modified_at", null] }, 1, 0] } } } }
  > ]).toArray()[0];
  > printjson(p);
  > const f = db.raw_festivals.aggregate([
  >   { $project: festivalDates() },
  >   { $group: { _id: null, 전체: { $sum: 1 },
  >       시작일실패: { $sum: { $cond: [{ $eq: ["$start_date", null] }, 1, 0] } },
  >       종료일실패: { $sum: { $cond: [{ $eq: ["$end_date", null] }, 1, 0] } },
  >       종료가시작보다앞: { $sum: { $cond: [{ $lt: ["$end_date", "$start_date"] }, 1, 0] }
  },
  >       종료2024이전: { $sum: { $cond: [{ $lt: ["$end_date", ISODate("2024-01-01")] }, 1,
  0] } } } }
  > ]).toArray()[0];
  > printjson(f);
  > EOF
# 두 파일이 받은 내용과 같은지 확인한다
[root@db2 ~]# md5sum lib.js preview_92.js
# 새 폴더 · 파일 소유자를 tourcollect 로 맞춘다
[root@db2 ~]# chown -R tourcollect:tourcollect /opt/tour-collector
# tour_writer 로 로그인해서 미리보기를 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/preview_92.js
```

> 비밀번호 입력 창이 나오면 직접 정한 비밀번호를 넣는다

- 고친 기록 — url 함수 (두 번).
- 원인: 처음 url 은 <a href="…"> 와 http · www 로 시작하는 글만 뽑았습니다.
- 조치 ①: href='…', 글 속 첫 http(s) 주소, 글 속 www.
- 주소까지 뽑게 변경.
- 조치 ②: 주소 이름(도메인)에 한글 허용(예: 겨울엔양평.kr).
- 확인: 홈페이지 원본이 있는 건수와 주소를 뽑은 건수를 나란히 세고, 못 뽑은 것 3개를 봅니다.

```bash
# 고치기 전 lib.js 를 백업한다
[root@db2 ~]# mkdir -p /root/backup/tour-collector && cp -p lib.js /root/backup/tour-collector/lib.js.before-url
# 새 url 함수 내용을 newurl.txt 로 만든다 (조치 ①)
[root@db2 ~]# cat > newurl.txt << 'EOF'
  > // url: 홈페이지 주소 하나 뽑기 — ① <a href="…"> 또는 href='…' ② 글 속 첫 http(s) 주소 ③ 글속 www. 주소(https:// 붙임), 없으면 null
  > function url(f) {
  >   const t = { $ifNull: [f, ""] };
  >   const U = "[A-Za-z0-9._~:/?#@!$&()*+,;=%\\-]+";
  >   return { $let: { vars: {
  >       a: { $regexFind: { input: t, regex: "href\\s*=\\s*[\"']([^\"']+)[\"']" } },
  >       b: { $regexFind: { input: t, regex: "https?://" + U } },
  >       c: { $regexFind: { input: t, regex: "www\\." + U } } },
  >     in: { $cond: [{ $ne: ["$$a", null] }, { $trim: { input: { $arrayElemAt: ["$$a.captur
  es", 0] } } },
  >       { $cond: [{ $ne: ["$$b", null] }, "$$b.match",
  >         { $cond: [{ $ne: ["$$c", null] }, { $concat: ["https://", "$$c.match"] }, null]
  }] }] } } };
  > }
  >
  > EOF
# lib.js 에서 "// url:" 부터 "// placeBase:" 앞까지를 새 함수로 바꾼다
[root@db2 ~]# python3 - << 'EOF'
  > src = open("lib.js", encoding="utf-8").read()
  > new = open("newurl.txt", encoding="utf-8").read()
  > start, end = src.index("// url:"), src.index("// placeBase:")
  > open("lib.js", "w", encoding="utf-8").write(src[:start] + new + src[end:])
  > print("url 함수 교체 완료")
  > EOF
# 바꾼 lib.js 가 받은 내용과 같은지 확인한다
[root@db2 ~]# md5sum lib.js
```

> c9ef5820a1a23032c99d09d00ade4f1e 이면 성공

```bash
# 임시 파일을 지우고 소유자를 tourcollect 로 맞춘다
[root@db2 ~]# rm -f newurl.txt && chown -R tourcollect:tourcollect /opt/tour-collector
# 홈페이지 주소를 다시 뽑아 건수를 확인하고, 아직 못 뽑은 것 3개를 본다 (저장하지 않음)
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > load("/opt/tour-collector/refine/lib.js");
  > db.raw_details.aggregate([
  >   { $project: { contenttypeid: 1, raw_h: nz("$homepage"), h: url("$homepage") } },
  >   { $group: { _id: "$contenttypeid",
  >       홈페이지원본있음: { $sum: { $cond: [{ $ne: ["$raw_h", null] }, 1, 0] } },
  >       홈페이지주소뽑음: { $sum: { $cond: [{ $ne: ["$h", null] }, 1, 0] } } } },
  >   { $sort: { _id: 1 } }
  > ]).forEach(printjson);
  > print("== 아직 못 뽑은 것 (있으면 3개)");
  > db.raw_details.aggregate([
  >   { $project: { raw_h: nz("$homepage"), h: url("$homepage") } },
  >   { $match: { raw_h: { $ne: null }, h: null } }, { $limit: 3 },
  >   { $project: { _id: 0, raw_h: { $substrCP: ["$raw_h", 0, 150] } } }
  > ]).forEach(printjson);
  > '
# 두 번째 수정 전 lib.js 를 백업한다
[root@db2 ~]# cp -p lib.js /root/backup/tour-collector/lib.js.before-url2
# 새 url 함수 (도메인에 한글 허용) 를 newurl.txt 로 만든다 (조치 ②)
[root@db2 ~]# cat > newurl.txt << 'EOF'
  > // url: 홈페이지 주소 하나 뽑기 — ① <a href="…"> 또는 href='…' ② 글 속 첫 http(s) 주소 ③ 글속 www. 주소(https:// 붙임), 없으면 null
  > //      주소 이름(도메인)에는 한글 허용(예: 겨울엔양평.kr), 뒤쪽 경로는 영문·숫자·기호만(뒤에
  붙은 한글 설명은 잘림)
  > function url(f) {
  >   const t = { $ifNull: [f, ""] };
  >   const H = "[A-Za-z0-9가-힣.\\-]+";
  >   const P = "(?:[/?#][A-Za-z0-9._~:/?#@!$&()*+,;=%\\-]*)?";
  >   return { $let: { vars: {
  >       a: { $regexFind: { input: t, regex: "href\\s*=\\s*[\"']([^\"']+)[\"']" } },
  >       b: { $regexFind: { input: t, regex: "https?://" + H + P } },
  >       c: { $regexFind: { input: t, regex: "www\\." + H + P } } },
  >     in: { $cond: [{ $ne: ["$$a", null] }, { $trim: { input: { $arrayElemAt: ["$$a.captur
  es", 0] } } },
  >       { $cond: [{ $ne: ["$$b", null] }, "$$b.match",
  >         { $cond: [{ $ne: ["$$c", null] }, { $concat: ["https://", "$$c.match"] }, null]
  }] }] } } };
  > }
  >
  > EOF
# lib.js 의 url 함수 부분만 바꾼다 (위와 같은 python3 스크립트를 그대로 다시 실행)
[root@db2 ~]# python3 - << 'EOF'
  > (조치 ① 과 같은 본문)
  > EOF
# 바꾼 lib.js 가 받은 내용과 같은지 확인한다
[root@db2 ~]# md5sum lib.js
```

> 9362e558f31115640c57eadf0d098c9a 이면 성공

```bash
# 임시 파일을 지우고 소유자를 맞춘다
[root@db2 ~]# rm -f newurl.txt && chown -R tourcollect:tourcollect /opt/tour-collector
# 건수를 다시 확인한다 — 위 확인 명령에 아래 「한글 도메인 예시」 묶음을 덧붙여 실행한다 (저장하지 않음)
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > (위 확인 명령과 같은 본문) + 아래 다섯 줄
  > print("== 한글 도메인 예시 (3개)");
  > db.raw_details.aggregate([
  >   { $project: { h: url("$homepage") } },
  >   { $match: { h: { $regex: "[가-힣]" } } }, { $limit: 3 },
  >   { $project: { _id: 0, h: 1 } }
  > ]).forEach(printjson);
  > '
```

### 3) 지역 코드 통일

- lib.js 끝에 「다른 원본 붙이기」 함수를 덧붙이고, 저장 없이 미리보기(preview_93.js)로 확인합니다.
- 덧붙이는 본문이 60줄을 넘어 전문은 싣지 않았습니다.
- regionStages : 법정동 코드 → sido_code · sigungu_code 와 코드표 공식 이름(sido · sigungu).시도가 2자리면 시군구 5자리 = 시도 + 시군구 3자리, 세종처럼 시도가 5자리면 시군구 코드 = 시도 코드
- detailStages : 상세(raw_details)를 contentid 로 붙여 소개 글 · 홈페이지 · 전화(목록에 없을 때)를 채움
- today : 오늘(한국 날짜)을 UTC 0시 날짜로 — 날짜만 쓰는 필드와 비교할 때
- congestionBase : 집중률 원본 → 정제 필드 ($project 에 넣음)
- placeLink : 정제된 관광지 컬렉션에서 시군구 코드 + 이름이 같은 곳의 _id 를 place_id 로

```bash
# 고치기 전 lib.js 를 백업한다
[root@db2 ~]# cp -p lib.js /root/backup/tour-collector/lib.js.before-93
# lib.js 끝에 9-3 함수를 덧붙인다
[root@db2 ~]# cat >> lib.js << 'EOF'
  > (본문 생략 — 위 함수 목록)
  > EOF
# 미리보기 파일 /opt/tour-collector/refine/preview_93.js 를 만든다 (저장하지 않음)
[root@db2 ~]# cat > preview_93.js << 'EOF'
  > // 9-3 미리보기: 지역 이름·상세·혼잡도 연결을 붙여 보고 저장하지 않음 ($merge 없음)
  > load("/opt/tour-collector/refine/lib.js");
  >
  > print("== ① 관광지 3건: 상세 있음(감곡매괴성모순례지성당) / 상세 없음(가거도) / 세종 1곳");
  > db.raw_places.aggregate([
  >   { $match: { _id: { $in: ["1114686", "127480"] } } },
  >   { $unionWith: { coll: "raw_places", pipeline: [{ $match: { lDongRegnCd: "36110" } }, {
  $limit: 1 }] } },
  >   { $project: placeBase() },
  >   ...regionStages(),
  >   ...detailStages(),
  >   { $project: { name: 1, sido: 1, sigungu: 1, sido_code: 1, sigungu_code: 1, manager_te
  l: 1, homepage: 1,
  >                 description: { $substrCP: [{ $ifNull: ["$description", ""] }, 0, 40] } }
  }
  > ]).forEach(printjson);
  >
  > print("== ② 축제 1건");
  > db.raw_festivals.aggregate([
  >   { $sort: { _id: 1 } }, { $limit: 1 },
  >   { $project: Object.assign(placeBase(), festivalDates()) },
  >   festivalFix(),
  >   ...regionStages(),
  >   ...detailStages(),
  >   { $project: { name: 1, start_date: 1, end_date: 1, sido: 1, sigungu: 1, sigungu_code:
  1, manager_tel: 1, homepage: 1 } }
  > ]).forEach(printjson);
  >
  > print("== ③ 혼잡도 3건 (오늘 이후, 경복궁 포함) + 관광지 연결 미리보기");
  > db.raw_congestion.aggregate([
  >   { $match: { tAtsNm: "경복궁" } }, { $sort: { baseYmd: 1 } }, { $limit: 1 },
  >   { $unionWith: { coll: "raw_congestion", pipeline: [{ $sort: { _id: 1 } }, { $limit: 2
  }] } },
  >   { $project: congestionBase() },
  >   { $match: { $expr: { $gte: ["$date", today()] } } },
  >   // 미리보기는 정제 places가 아직 없어서 raw_places에서 같은 규칙(시군구 5자리 + 이름)으로
  찾아봄
  >   { $lookup: { from: "raw_places", let: { s: "$sigungu_code", n: "$name" },
  >       pipeline: [{ $match: { $expr: { $and: [
  >         { $eq: [{ $concat: ["$lDongRegnCd", "$lDongSignguCd"] }, "$$s"] }, { $eq: ["$tit
  le", "$$n"] }] } } },
  >         { $limit: 1 }, { $project: { _id: 1 } }],
  >       as: "_p" } },
  >   { $set: { place_id: { $ifNull: [{ $first: "$_p._id" }, null] } } },
  >   { $unset: "_p" }
  > ]).forEach(printjson);
  >
  > print("== ④ 지역 점검: 관광지·축제에서 지역 이름이 비는 건수, 세종 코드 모양");
  > for (const [coll, extra] of [["raw_places", {}], ["raw_festivals", festivalDates()]]) {
  >   const r = db[coll].aggregate([
  >     { $project: Object.assign(placeBase(), extra) },
  >     ...regionStages(),
  >     { $group: { _id: null, 전체: { $sum: 1 },
  >         시도없음: { $sum: { $cond: [{ $eq: ["$sido", null] }, 1, 0] } },
  >         시군구없음: { $sum: { $cond: [{ $eq: ["$sigungu", null] }, 1, 0] } },
  >         시군구코드없음: { $sum: { $cond: [{ $eq: ["$sigungu_code", null] }, 1, 0] } } } }
  >   ]).toArray()[0];
  >   print(coll); printjson(r);
  > }
  > print("세종(36110) 관광지의 lDongSignguCd 모양:");
  > printjson(db.raw_places.aggregate([{ $match: { lDongRegnCd: "36110" } },
  >   { $group: { _id: "$lDongSignguCd", n: { $sum: 1 } } }]).toArray());
  > print("코드표에 세종 시군구가 있는지:");
  > printjson(db.raw_ldong_codes.find({ _id: /^36110-/ }).limit(3).toArray());
  > EOF
# 두 파일이 받은 내용과 같은지 확인한다
[root@db2 ~]# md5sum lib.js preview_93.js
# 소유자를 맞춘다
[root@db2 ~]# chown -R tourcollect:tourcollect /opt/tour-collector
# 미리보기를 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/preview_93.js
```

> 비밀번호 입력 창이 나오면 직접 정한 비밀번호를 넣는다

### 4) 정제 결과 저장

- refine_all.js 가 raw_* 를 읽어 places · festivals · place_congestion 을 만듭니다.
- 원본은 그대로 두고, 다시 돌리면 덮어씁니다(places · festivals 는 $merge, place_congestion 은$out 으로 매번 새로 만듦).

```bash
# 작업 위치로 이동한다
[root@db2 ~]# cd /opt/tour-collector/refine
# 현재 위치를 확인한다
[root@db2 ~]# pwd
# 정제 실행 파일 /opt/tour-collector/refine/refine_all.js 를 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > refine_all.js << 'EOF'
  > // 9-4 정제 실행: raw_* → places · festivals · place_congestion (원본은 그대로, 다시 돌리면 덮어씀)
  > // 실행: mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/refine_all.js
  > load("/opt/tour-collector/refine/lib.js");
  >
  > function step(label, fn) {
  >   const t0 = Date.now();
  >   fn();
  >   print(` ${label} 끝 (${((Date.now() - t0) / 1000).toFixed(1)}초)`);
  > }
  >
  > print("== ① places (관광지)");
  > step("places", () => db.raw_places.aggregate([
  >   { $project: placeBase() },
  >   ...regionStages(),
  >   ...detailStages(),
  >   { $set: { refined_at: "$$NOW" } },
  >   { $merge: { into: "places", on: "_id", whenMatched: "replace", whenNotMatched: "inser
  t" } }
  > ]).toArray());
  >
  > print("== ② festivals (축제, 종료일 2024-01-01 이후)");
  > step("festivals", () => db.raw_festivals.aggregate([
  >   { $project: Object.assign(placeBase(), festivalDates(), { place: { $literal: null } })
  },
  >   festivalFix(),
  >   { $match: { $expr: { $gte: ["$end_date", ISODate("2024-01-01")] } } },
  >   ...regionStages(),
  >   ...detailStages(),
  >   { $set: { refined_at: "$$NOW" } },
  >   { $merge: { into: "festivals", on: "_id", whenMatched: "replace", whenNotMatched: "ins
  ert" } }
  > ]).toArray());
  >
  > print("== ③ 혼잡도 연결용 인덱스 (places: 시군구 코드 + 이름)");
  > step("index", () => db.places.createIndex({ sigungu_code: 1, name: 1 }, { name: "sigungu_code_name" }));
  >
  > print("== ④ place_congestion (오늘 이후만, 매번 새로 만듦)");
  > step("place_congestion", () => db.raw_congestion.aggregate([
  >   { $project: congestionBase() },
  >   { $match: { $expr: { $gte: ["$date", today()] } } },
  >   ...placeLink("places"),
  >   { $set: { refined_at: "$$NOW" } },
  >   { $out: "place_congestion" }
  > ]).toArray());
  >
  > print("== ⑤ 결과 건수");
  > printjson({
  >   places: db.places.countDocuments({}),
  >   places_소개있음: db.places.countDocuments({ description: { $ne: null } }),
  >   places_홈페이지있음: db.places.countDocuments({ homepage: { $ne: null } }),
  >   places_좌표없음: db.places.countDocuments({ lat: null }),
  >   festivals: db.festivals.countDocuments({}),
  >   festivals_전화있음: db.festivals.countDocuments({ manager_tel: { $ne: null } }),
  >   place_congestion: db.place_congestion.countDocuments({}),
  >   혼잡도_연결된행: db.place_congestion.countDocuments({ place_id: { $ne: null } })
  > });
  > const linked = db.place_congestion.aggregate([
  >   { $group: { _id: { s: "$sigungu_code", n: "$name" }, linked: { $max: { $cond: [{ $ne:
  ["$place_id", null] }, 1, 0] } } } },
  >   { $group: { _id: null, 혼잡도관광지: { $sum: 1 }, 연결된관광지: { $sum: "$linked" } } }
  > ]).toArray()[0];
  > printjson(linked);
  > EOF
# 파일이 깨지지 않고 그대로 들어갔는지 확인한다
[root@db2 ~]# md5sum refine_all.js
```

> 붙여 넣기 화면이 겹쳐 보여도 이 값이 받은 값과 같으면 정상

```bash
# 소유자를 수집 계정으로 맞춘다
[root@db2 ~]# chown -R tourcollect:tourcollect /opt/tour-collector
# 정제를 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/refine_all.js
```

> 비밀번호 입력 창이 나오면 직접 정한 비밀번호를 넣는다. 끝에 ⑤ 결과 건수가 찍힌다

### 5) 결과 확인

- 검증 파일 check_95.js 는 읽기만 하고 저장하지 않습니다.
- 본문이 60줄을 넘어 전문은 싣지 않았습니다.
- norm : 이름 비교용 — 괄호 앞부분만 남기고 공백 제거 (예: "경복궁 (사적)" → "경복궁")
- ① 꼭 있어야 하는 값이 빠진 건수 — places 이름 · 시군구 코드 · 시도명, festivals 이름 · 시작일 ·종료일 · 종료가 시작보다 빠름, 혼잡도 날짜 · 집중률. 모두 0 이어야 정상
- ② places 에서 같은 시군구에 이름이 같은 관광지 묶음 (혼잡도 연결 때 _id 가 작은 쪽으로 붙음)
- ③ 혼잡도와 연결 안 된 관광지의 원인 분류 — A 시군구에 관광지 없음 / B 공백 · 괄호만 다름 / C 이름 일부 포함 / D 후보 없음. 합계가 연결 안 된 관광지 수와 같아야 함

```bash
# 작업 위치로 이동한다
[root@db2 ~]# cd /opt/tour-collector/refine
# 현재 위치를 확인한다
[root@db2 ~]# pwd
# 검증 파일 /opt/tour-collector/refine/check_95.js 를 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > check_95.js << 'EOF'
  > (본문 생략 — 위 단계 목록)
  > EOF
# 파일이 온전히 들어갔는지 확인한다
[root@db2 ~]# md5sum check_95.js
# 소유자를 수집 계정으로 맞춘다
[root@db2 ~]# chown tourcollect:tourcollect check_95.js
# 검증을 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/check_95.js
```

> 비밀번호 입력 창이 나오면 직접 정한 비밀번호를 넣는다. ① 이 모두 0 이면 정상

> ② 의 중복은 4묶음이며 TourAPI 중복 등록이라 허용한다 (11-2 검사 파일의 주석 기준)

### 6) 이름 맞추기 규칙 추가

- 원인: 5)의 ③ 에서 혼잡도 이름과 관광지 이름이 공백 · 괄호만 달라 연결되지 않는 곳(B)이 나왔습니다.
- 조치: 비교용 이름 name_key 를 만들어 시군구 코드 + name_key 로 연결하게 lib.js 를 전체 다시 만들고, refine_all.js 의 연결용 인덱스를 name_key 로 바꿉니다.
- 확인: 정제를 다시 실행한 뒤 5)의 검증에서 B 가 사라졌는지 봅니다.
- lib.js 는 60줄을 넘어 전문을 싣지 않았습니다.
- 2) · 3)의 최종판에서 바뀐 곳은 셋입니다.
- nameKey (새 함수) : 괄호 앞부분만 남기고 공백을 모두 제거, 빈 결과는 null. 예) "방호정 감입곡류천 (청송 국가지질공원)" → "방호정감입곡류천", "월아산 숲속의 진주" → "월아산숲속의진주"
- placeBase · congestionBase : name_key 필드를 더함 (각각 title, tAtsNm 에서)
- placeLink : 시군구 코드 + name_key 가 같은 곳을 찾고, 후보가 여러 곳이면 ① 이름이 글자 그대로같은 곳 ② _id 가 작은 곳 순으로 하나만

```bash
# 작업 위치로 이동한다
[root@db2 ~]# cd /opt/tour-collector/refine
# 현재 위치를 확인한다
[root@db2 ~]# pwd
# 바꾸기 전 파일을 백업한다 (되돌릴 때 사용)
[root@db2 ~]# cp -p lib.js lib.js.before-96
[root@db2 ~]# cp -p refine_all.js refine_all.js.before-96
# lib.js 전체를 다시 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > lib.js << 'EOF'
  > (본문 생략 — 위 바뀐 곳 목록)
  > EOF
# lib.js 가 온전히 들어갔는지 확인한다
[root@db2 ~]# md5sum lib.js
# refine_all.js 의 ③ 인덱스 두 줄만 name_key 로 바꾼다
[root@db2 ~]# sed -i 's/{ sigungu_code: 1, name: 1 }, { name: "sigungu_code_name" }/{ sigungu_code: 1, name_key: 1 }, { name: "sigungu_code_name_key" }/; s/(places: 시군구 코드 + 이름)/(places: 시군구 코드 + 비교용 이름)/' refine_all.js
# 바뀐 두 줄과 파일을 확인한다
[root@db2 ~]# grep -n "name_key\|비교용" refine_all.js
[root@db2 ~]# md5sum refine_all.js
# 소유자를 수집 계정으로 맞춘다
[root@db2 ~]# chown tourcollect:tourcollect lib.js refine_all.js lib.js.before-96 refine_all.js.before-96
# 정제를 다시 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/refine_all.js
# 더 이상 쓰지 않는 옛 인덱스를 지우고 places 인덱스 목록을 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval 'db.places.dropIndex("sigungu_code_name"); db.places.getIndexes().forEach(i => print(i.name))'
# 5)의 검증을 다시 돌려 B 가 사라졌는지 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/check_95.js
```

> 세 번 모두 비밀번호 입력 창에는 직접 정한 비밀번호를 넣는다. ③ 분류에서 B_공백괄호만다름 이 없으면 성공

## 10. 인덱스

- 정제 컬렉션에 검색용 인덱스를 만들고 실행 계획으로 쓰이는지 확인합니다.
- 모든 명령은 tour_writer 로 실행하며, 비밀번호 입력 창에는 직접 정한 비밀번호를 넣습니다.

### 1) contentid UNIQUE

- _id = contentid 라서 고유 인덱스를 따로 만들지 않고 확인만 합니다.

```bash
# 작업 위치를 확인한다
[root@db2 ~]# pwd
# _id 인덱스 확인 + 원본 contentid 수와 비교 + 중복 _id 넣기를 시도한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // ① 두 컬렉션의 인덱스 목록 (이름과 키)
  > ["places", "festivals"].forEach(c => {
  >   print("== " + c + " 인덱스");
  >   db[c].getIndexes().forEach(i => print(" " + i.name + " " + JSON.stringify(i.key)));
  > });
  >
  > // ② _id가 문자열 contentid인지, 원본의 서로 다른 contentid 수와 같은지
  > print("== _id와 원본 contentid 비교");
  > printjson({
  >   places: db.places.countDocuments({}),
  >   places_id문자열: db.places.countDocuments({ _id: { $type: "string" } }),
  >   raw_places_contentid종류: db.raw_places.distinct("contentid").length,
  >   festivals: db.festivals.countDocuments({}),
  >   festivals_id문자열: db.festivals.countDocuments({ _id: { $type: "string" } }),
  >   raw_festivals_contentid종류: db.raw_festivals.distinct("contentid").length
  > });
  >
  > // ③ 이미 있는 _id(경복궁 126508)를 한 번 더 넣어 보기 → 거절되어야 정상
  > print("== 중복 _id 넣기 시도");
  > try { db.places.insertOne({ _id: "126508", name: "중복시험" }); print(" 넣어짐 (비정
  상)"); }
  > catch (e) { print(" 거절됨: " + e.message.split(" dup key")[0]); }
  > '
```

> ② 의 건수 셋이 컬렉션마다 같고, ③ 이 「거절됨」 이면 성공

### 2) 지역 인덱스

```bash
# 지역 인덱스를 만들고 인덱스 목록을 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // ① places: 시도 → 시군구 순서 인덱스
  > print("places 생성: " + db.places.createIndex({ sido_code: 1, sigungu_code: 1 }, { name:"sido_code_sigungu_code" }));
  >
  > // ② festivals: 같은 인덱스
  > print("festivals 생성: " + db.festivals.createIndex({ sido_code: 1, sigungu_code: 1 }, {name: "sido_code_sigungu_code" }));
  >
  > // ③ 두 컬렉션의 인덱스 목록 다시 보기
  > ["places", "festivals"].forEach(c => {
  >   print("== " + c + " 인덱스");
  >   db[c].getIndexes().forEach(i => print(" " + i.name + " " + JSON.stringify(i.key)));
  > });
  > '
```

> 두 컬렉션 목록에 sido_code_sigungu_code 가 보이면 성공

### 3) 축제 인덱스

```bash
# 축제 기간 인덱스를 만들고 인덱스 목록을 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // ① festivals: 시군구(같은 값) → 시작일·종료일(범위) 순서 인덱스
  > print("festivals 생성: " + db.festivals.createIndex({ sigungu_code: 1, start_date: 1, end_date: 1 }, { name: "sigungu_code_start_date_end_date" }));
  >
  > // ② festivals 인덱스 목록 다시 보기
  > print("== festivals 인덱스");
  > db.festivals.getIndexes().forEach(i => print(" " + i.name + " " + JSON.stringify(i.ke
  y)));
  > '
```

> 목록에 sigungu_code_start_date_end_date 가 보이면 성공

### 4) 인덱스 사용 확인

- 검색 6개의 실행 계획을 봅니다.
- 읽기만 합니다.

```bash
# 검색 6개의 실행 계획을 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // 실행 계획에서 단계와 인덱스 이름을 뽑아 한 줄로 보여 주는 함수
  > function show(label, coll, q, hint) {
  >   let cur = db[coll].find(q);
  >   if (hint) cur = cur.hint(hint);
  >   const ex = cur.explain("executionStats");
  >   const wp = ex.queryPlanner.winningPlan.queryPlan || ex.queryPlanner.winningPlan;
  >   const stages = [], idx = [];
  >   (function walk(p) { if (!p) return; stages.push(p.stage); if (p.indexName) idx.push(p.
  indexName);
  >     walk(p.inputStage); (p.inputStages || []).forEach(walk); })(wp);
  >   const s = ex.executionStats;
  >   print(label);
  >   print(`   단계: ${stages.join(" ← ")} | 인덱스: ${idx.join(", ") || "(없음)"}`);
  >   print(`   결과 ${s.nReturned}건 / 읽은 키 ${s.totalKeysExamined} / 읽은 문서 ${s.totalDo
  csExamined}`);
  > }
  >
  > // 검색 기간: 2026-11-10 ~ 2026-12-31 (날짜는 UTC 0시로 저장돼 있음)
  > const 시작 = ISODate("2026-11-10"), 끝 = ISODate("2026-12-31");
  >
  > // ① ~ ③ 관광지 지역 검색
  > show("① 관광지 서울 전체", "places", { sido_code: "11" });
  > show("② 관광지 서울 종로구", "places", { sido_code: "11", sigungu_code: "11110" });
  > show("③ 관광지 시군구만 종로구", "places", { sigungu_code: "11110" });
  >
  > // ④ ~ ⑤ 축제: 지역 + 기간과 하루라도 겹침 (시작일 <= 끝, 종료일 >= 시작)
  > show("④ 축제 의왕시 + 기간", "festivals", { sigungu_code: "41430", start_date: { $lte: 끝}, end_date: { $gte: 시작 } });
  > show("⑤ 축제 경기도 + 기간", "festivals", { sido_code: "41", start_date: { $lte: 끝 }, end_date: { $gte: 시작 } });
  >
  > // ⑥ 비교: ①을 인덱스 없이 (컬렉션 전체 읽기 강제)
  > show("⑥ (비교) 관광지 서울 전체, 인덱스 없이", "places", { sido_code: "11" }, { $natural:1 });
  > '
```

> 줄마다 단계 · 쓰인 인덱스 이름 · 결과 건수 / 읽은 키 / 읽은 문서가 찍힌다

### 5) 혼잡도 인덱스

- place_congestion 은 정제 때마다 $out 으로 새로 만들어지므로, 인덱스를 만든 뒤 정제를 다시 돌려인덱스가 남는지까지 확인합니다.

```bash
# 혼잡도 인덱스 만들기 → 정제 다시 실행($out) → 인덱스가 남았는지 + 사용 확인
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // 실행 계획 요약 함수 (10-4와 같음)
  > function show(label, coll, q) {
  >   const ex = db[coll].find(q).explain("executionStats");
  >   const wp = ex.queryPlanner.winningPlan.queryPlan || ex.queryPlanner.winningPlan;
  >   const stages = [], idx = [];
  >   (function walk(p) { if (!p) return; stages.push(p.stage); if (p.indexName) idx.push(p.
  indexName);
  >     walk(p.inputStage); (p.inputStages || []).forEach(walk); })(wp);
  >   const s = ex.executionStats;
  >   print(label);
  >   print(`   단계: ${stages.join(" ← ")} | 인덱스: ${idx.join(", ") || "(없음)"}`);
  >   print(`   결과 ${s.nReturned}건 / 읽은 키 ${s.totalKeysExamined} / 읽은 문서 ${s.totalDo
  csExamined}`);
  > }
  > function list(c) {
  >   db[c].getIndexes().forEach(i => print(" " + i.name + " " + JSON.stringify(i.key)));
  > }
  >
  > // ① 혼잡도 인덱스 두 개 만들기
  > print("생성: " + db.place_congestion.createIndex({ place_id: 1, date: 1 }, { name: "place_id_date" }));
  > print("생성: " + db.place_congestion.createIndex({ sigungu_code: 1, date: 1, rate: 1 },{ name: "sigungu_code_date_rate" }));
  > print("== 만든 직후 인덱스");
  > list("place_congestion");
  >
  > // ② 정제 다시 실행 → place_congestion이 $out으로 새로 만들어짐
  > print("== refine_all.js 다시 실행");
  > load("/opt/tour-collector/refine/refine_all.js");
  >
  > // ③ 새로 만들어진 뒤에도 인덱스가 남아 있는지
  > print("== $out 뒤 인덱스");
  > list("place_congestion");
  >
  > // ④ 사용 확인: 경복궁 11-15~11-21 혼잡도 / 종로구 11-15에 집중률 30 이하인 곳
  > show("④-1 경복궁 일주일 혼잡도", "place_congestion",
  >   { place_id: "126508", date: { $gte: ISODate("2026-11-15"), $lte: ISODate("2026-11-21")
  } });
  > show("④-2 종로구 11-15 한산한 곳(집중률 30 이하)", "place_congestion",
  >   { sigungu_code: "11110", date: ISODate("2026-11-15"), rate: { $lte: 30 } });
  > '
```

> 「$out 뒤 인덱스」 목록에 place_id_date · sigungu_code_date_rate 가 그대로 있는지 본다

### 6) 소개글 검색 인덱스

- 이름 + 소개 글에 텍스트 인덱스를 만듭니다.
- 한국어 분석기가 없어 default_language: "none" 으로 두며, 그래서 생기는 한계(부분 일치와 건수 차이)도 같이 확인합니다.

```bash
# 텍스트 인덱스 만들기 + 키워드 검색 · 실행 계획 · 한계 확인
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // ① places·festivals에 이름+소개 글 텍스트 인덱스 (한국어 분석기 없음 → language none)
  > const opt = { name: "text_name_description", default_language: "none", weights: { name:10, description: 2 } };
  > print("places 생성: " + db.places.createIndex({ name: "text", description: "text" }, opt));
  > print("festivals 생성: " + db.festivals.createIndex({ name: "text", description: "text"}, opt));
  >
  > // ② 키워드 검색: 점수(textScore) 높은 순 5건
  > function search(c, word) {
  >   print(`== ${c} "${word}" 검색: ${db[c].countDocuments({ $text: { $search: word } })}
  건, 상위 5건`);
  >   db[c].find({ $text: { $search: word } }, { name: 1, sigungu: 1, score: { $meta: "textS
  core" } })
  >     .sort({ score: { $meta: "textScore" } }).limit(5)
  >     .forEach(d => print(`   ${d.score.toFixed(2)} ${d.sigungu} | ${d.name}`));
  > }
  > search("places", "한옥");
  > search("festivals", "불꽃");
  >
  > // ③ 실행 계획: 텍스트 인덱스를 쓰는지
  > const wp0 = db.places.find({ $text: { $search: "한옥" } }).explain().queryPlanner.winningPlan;
  > const wp = wp0.queryPlan || wp0, st = [], ix = [];
  > (function walk(p) { if (!p) return; st.push(p.stage); if (p.indexName) ix.push(p.indexName);
  >   walk(p.inputStage); (p.inputStages || []).forEach(walk); })(wp);
  > print(`== 실행 계획: ${st.join(" ← ")} | 인덱스: ${[...new Set(ix)].join(", ")}`);
  >
  > // ④ 한계 확인: 이름에 "한옥"이 들어간 관광지 수 (부분 일치) vs $text로 찾은 수
  > printjson({
  >   이름에_한옥_포함_부분일치: db.places.countDocuments({ name: /한옥/ }),
  >   text로_찾은_전체: db.places.countDocuments({ $text: { $search: "한옥" } })
  > });
  >
  > // ⑤ 최종 인덱스 목록
  > ["places", "festivals"].forEach(c => {
  >   print("== " + c + " 인덱스");
  >   db[c].getIndexes().forEach(i => print(" " + i.name + " " + JSON.stringify(i.key)));
  > });
  > '
```

> ③ 의 인덱스 이름이 text_name_description 이면 텍스트 인덱스를 쓰는 것이다

## 11. 수집 기록 및 검증

- 수집 · 검사 · 백업을 실행할 때마다 collect_logs 컬렉션에 1건씩 기록하고, 매일 검사 파일로 정제결과를 확인한 뒤, systemd 타이머로 하루 두 번 자동 실행합니다.

### 1) collect_logs 기록

- collect.py 를 전체 다시 만들어, 작업을 실행할 때마다 결과를 collect_logs 에 1건 남기게 합니다(성공 · 한도 도달 · 실패 모두).
- 본문이 60줄을 넘어 전문은 싣지 않았습니다.
- 사용: sudo -u tourcollect venv/bin/python collect.py
<codes|places|festivals|congestion|details>

- codes : 법정동 시도 · 시군구 코드표 → raw_ldong_codes
- places : 관광지 목록(contentTypeId=12) → raw_places
- festivals : 축제 목록(eventStartDate=20240101 부터) → raw_festivals
- congestion : 시군구마다 집중률 30일 → raw_congestion (codes 를 먼저 실행)
- details : 상세(소개 글 · 홈페이지)를 오늘 남은 한도만큼 → raw_details. 순서는 축제 → 혼잡도 있는 관광지 → 나머지 관광지, 이미 받은 것은 건너뜀
- run : 작업을 실행하고 collect_logs 에 job · status(ok / limit / error) · started_at ·finished_at · seconds · result · usage · error 를 1건 기록

```bash
# 작업 위치로 이동한다
[root@db2 ~]# cd /opt/tour-collector
# 작업 위치를 확인한다
[root@db2 ~]# pwd
# 바꾸기 전 collect.py 를 백업한다
[root@db2 ~]# cp -p collect.py /root/backup/tour-collector/collect.py.before-111
# /opt/tour-collector/collect.py 전체를 다시 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > collect.py << 'EOF'
  > (본문 생략 — 위 작업 목록)
  > EOF
# 파일이 온전히 들어갔는지 확인한다
[root@db2 ~]# md5sum collect.py
# 소유자를 수집 계정으로 맞춘다
[root@db2 ~]# chown tourcollect:tourcollect collect.py
# 문법을 확인한다
[root@db2 ~]# sudo -u tourcollect venv/bin/python -m py_compile collect.py
```

> 아무것도 안 나오면 정상

```bash
# 시험 ① 코드표를 다시 받는다
[root@db2 ~]# sudo -u tourcollect venv/bin/python collect.py codes
```

> status ok 로 기록되면 성공 (ldongCode2 약 17번 사용, 그날 처음 쓰는 기능이라 여유 충분)

```bash
# 시험 ② 상세를 다시 실행한다
[root@db2 ~]# sudo -u tourcollect venv/bin/python collect.py details
```

> 그날 한도를 이미 다 써서 API 를 부르지 않고 바로 멈춘다 → status limit 로 기록되면 성공

```bash
# collect_logs 에 2건이 남았는지 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // 최근 기록부터, 시각은 한국 시각으로 보기
  > db.collect_logs.find({}, { _id: 0 }).sort({ started_at: -1 }).forEach(d => {
  >   print(`${d.started_at.toLocaleString("ko-KR", { timeZone: "Asia/Seoul" })} | ${d.job}
  | ${d.status} | ${d.seconds}초`);
  >   print(" result " + JSON.stringify(d.result));
  >   print(" usage " + JSON.stringify(d.usage) + " | error " + d.error);
  > });
  > '
```

> 비밀번호 입력 창에는 직접 정한 비밀번호를 넣는다. codes ok, details limit 두 건이 보이면 성공

### 2) 건수 및 중복 검사

- 매일 검사 파일 check_daily.js 를 만듭니다.
- 읽기만 하고, 결과 요약 1건만 collect_logs 에 남깁니다(job: check, status: ok / warn).
- 본문이 60줄을 넘어 전문은 싣지 않았습니다.
- ① 건수 : places = raw_places / festivals = raw_festivals / place_congestion = 원본 중 오늘이후 / places 소개 있음 ≤ 받은 관광지 상세
- ② 중복 : places 같은 시군구 · 같은 이름 묶음(4 이하 — 9-5 에서 확인한 4묶음은 TourAPI 중복 등록이라 허용) / festivals 같은 시군구 · 이름 · 시작일(0) / 혼잡도 같은 관광지 · 같은 날짜(0)
- 줄마다 「정상」 또는 「확인필요」 를 찍고, 끝에 「검사 N개 중 확인 필요 M개」

```bash
# 정제 파일 폴더로 이동한다
[root@db2 ~]# cd /opt/tour-collector/refine
# 작업 위치를 확인한다
[root@db2 ~]# pwd
# 매일 검사 파일 /opt/tour-collector/refine/check_daily.js 를 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > check_daily.js << 'EOF'
  > (본문 생략 — 위 검사 목록)
  > EOF
# 파일이 온전히 들어갔는지 확인한다
[root@db2 ~]# md5sum check_daily.js
# 소유자를 수집 계정으로 맞춘다
[root@db2 ~]# chown tourcollect:tourcollect check_daily.js
# 검사를 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/check_daily.js
```

> 비밀번호 입력 창에는 직접 정한 비밀번호를 넣는다

- 고친 기록 — placeLink.
- 원인: 한 관광지(place_id)에 이름이 다른 혼잡도가 여럿 붙어 같은 날짜가 두 번 생길 수 있습니다(검사 ② 의 「혼잡도 같은 관광지 · 같은 날짜」).
- 조치: 맞는 정도가 가장 높은 혼잡도 하나만 남기게 placeLink 를 바꿉니다.
- 확인: 정제와 검사를 다시 실행합니다.

```bash
# 작업 위치를 확인한다
[root@db2 ~]# pwd
# 바꾸기 전 lib.js 를 백업한다
[root@db2 ~]# cp -p lib.js lib.js.before-112
# lib.js 에서 맨 끝 placeLink 부분(주석 줄부터 파일 끝까지)만 지운다
[root@db2 ~]# sed -i '/^\/\/ placeLink:/,$d' lib.js
# 지운 자리에 새 placeLink 를 붙인다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat >> lib.js << 'EOF'
  > // placeLink: 정제된 관광지 컬렉션에서 시군구 코드 + 비교용 이름(name_key)이 같은 곳의 _id를place_id로 (9-6)
  > //   후보가 여러 곳이면 ① 이름이 글자 그대로 같은 곳 ② _id가 작은 곳 순으로 하나만
  > //   한 관광지에 이름이 다른 혼잡도가 여럿 붙으면 하나만 남김 (11-2)
  > //     맞는 정도: 3 글자 그대로 같음 > 2 공백만 다름 > 1 괄호 안이 다름 → 가장 높은 것만, 같
  으면 이름순 첫 번째
  > function placeLink(placesColl) {
  >   const noSpace = e => ({ $replaceAll: { input: e, find: " ", replacement: "" } });
  >   return [
  >     { $lookup: { from: placesColl, let: { s: "$sigungu_code", k: "$name_key", n: "$name"
  },
  >         pipeline: [{ $match: { $expr: { $and: [{ $ne: ["$$k", null] },
  >                      { $eq: ["$sigungu_code", "$$s"] }, { $eq: ["$name_key", "$$k"] }] }
  } },
  >                    { $set: { _exact: { $cond: [{ $eq: ["$name", "$$n"] }, 1, 0] } } },
  >                    { $sort: { _exact: -1, _id: 1 } }, { $limit: 1 }, { $project: { _id:
  1, name: 1 } }],
  >         as: "_p" } },
  >     { $set: {
  >         place_id: { $ifNull: [{ $first: "$_p._id" }, null] },
  >         _lv: { $let: { vars: { pn: { $first: "$_p.name" } }, in: { $switch: { branches:
  [
  >           { case: { $eq: [{ $size: "$_p" }, 0] }, then: 0 },
  >           { case: { $eq: ["$$pn", "$name"] }, then: 3 },
  >           { case: { $eq: [noSpace("$$pn"), noSpace("$name")] }, then: 2 }], default: 1 }
  } } } } },
  >     { $setWindowFields: { partitionBy: { $ifNull: ["$place_id", "$_id"] }, output: { _be
  st: { $max: "$_lv" } } } },
  >     { $set: { place_id: { $cond: [{ $lt: ["$_lv", "$_best"] }, null, "$place_id"] } } },
  >     { $setWindowFields: { partitionBy: { $ifNull: ["$place_id", "$_id"] }, output: { _fi
  rst: { $min: "$name" } } } },
  >     { $set: { place_id: { $cond: [{ $and: [{ $ne: ["$place_id", null] }, { $ne: ["$nam
  e", "$_first"] }] }, null, "$place_id"] } } },
  >     { $unset: ["_p", "_lv", "_best", "_first"] }
  >   ];
  > }
  > EOF
# 파일이 온전히 들어갔는지 확인한다
[root@db2 ~]# md5sum lib.js
# 소유자를 수집 계정으로 맞춘다
[root@db2 ~]# chown tourcollect:tourcollect lib.js lib.js.before-112
# 정제를 다시 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/refine_all.js
# 검사를 다시 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/check_daily.js
```

> 「혼잡도 같은 관광지·같은 날짜」 가 0 이고 정상으로 찍히면 성공

### 3) 필수 필드 및 날짜 형식 검사

- check_daily.js 를 다시 만들어 ③ 필수 필드 ④ 날짜 검사를 더합니다.
- 본문이 60줄을 넘어 전문은 싣지 않았습니다.
- ① 건수 ② 중복은 2)와 같습니다.
- ③ 필수 : places 이름 · 시도 · 시군구 · 코드 빠짐(0) / places 좌표 없음(19 이하 — 9-4 기준) /places 좌표 한쪽만 있음(0) / festivals 이름 · 지역 · 날짜 · 기준연월 빠짐(0) / 혼잡도 이름 ·시군구 · 날짜 · 집중률 빠짐(0)
- ④ 날짜 : festivals 시작 · 종료일이 날짜형 아님(0) / 날짜가 UTC 0시 아님(0) / 종료일 < 시작일(0) / 종료일 2024-01-01 이전(0) / 혼잡도 날짜가 날짜형 아님(0) / 혼잡도 첫날 = 오늘 / 혼잡도 마지막 날이 오늘부터 +28일 이상(예측 하루 늦음까지 허용)

```bash
# 작업 위치를 확인한다
[root@db2 ~]# pwd
# 바꾸기 전 check_daily.js 를 백업한다
[root@db2 ~]# cp -p check_daily.js check_daily.js.before-113
# 매일 검사 파일을 다시 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > check_daily.js << 'EOF'
  > (본문 생략 — 위 검사 목록)
  > EOF
# 파일이 온전히 들어갔는지 확인한다
[root@db2 ~]# md5sum check_daily.js
# 소유자를 수집 계정으로 맞춘다
[root@db2 ~]# chown tourcollect:tourcollect check_daily.js check_daily.js.before-113
# 검사를 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/check_daily.js
```

> 비밀번호 입력 창에는 직접 정한 비밀번호를 넣는다

- 고친 기록 — nameKey.
- 원인: 혼잡도 필수 필드 검사에서 빈 행이 나와, 필드별 빈 행 수와 그 행의 이름을 보니 이름이 괄호로시작하면 name_key 가 비었습니다(예: "(구) 군산세관 본관").
- 조치: 이름이 괄호로 시작하면 앞 괄호 묶음을 건너뛰게 nameKey 를 바꿉니다(→ "군산세관본관").
- 확인: 정제와 매일 검사를 다시 실행합니다.

```bash
# 필드별로 빈 행 수와 빈 행의 혼잡도 이름을 본다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // ① 다섯 필드 각각 비어 있는 행 수
  > ["name", "name_key", "sigungu_code", "date", "rate"].forEach(f =>
  >   print(`${f} 빈 행: ${db.place_congestion.countDocuments({ $or: [{ [f]: null }, { [f]:
  "" }] })}`));
  >
  > // ② 하나라도 빈 행의 이름별 묶음 (시군구, 이름, name_key, 행 수)
  > db.place_congestion.aggregate([
  >   { $match: { $or: [{ name: null }, { name_key: null }, { sigungu_code: null }, { date:
  null }, { rate: null }] } },
  >   { $group: { _id: { sg: "$sigungu", n: "$name", k: "$name_key" }, rows: { $sum: 1 } } }
  > ]).forEach(g => print(`   ${g._id.sg} | 이름 "${g._id.n}" | name_key ${g._id.k} | ${g.ro
  ws}행`));
  > '
# 작업 위치를 확인한다
[root@db2 ~]# pwd
# 바꾸기 전 lib.js 를 백업한다
[root@db2 ~]# cp -p lib.js lib.js.before-113
# nameKey 함수만 바꾸는 파이썬 파일 /tmp/p113.py 를 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > /tmp/p113.py << 'EOF'
  > p = 'lib.js'
  > s = open(p, encoding='utf-8').read()
  > old = '''// nameKey: 혼잡도 연결용 비교 이름 — 괄호 앞부분만 남기고 공백 모두 제거, 빈 결과는null (9-6)
  > //   예) "방호정 감입곡류천 (청송 국가지질공원)" → "방호정감입곡류천", "월아산 숲속의 진주" →
  "월아산숲속의진주"
  > function nameKey(f) {
  >   return nz({ $replaceAll: { input: { $getField: { field: "match",
  >     input: { $regexFind: { input: { $ifNull: [f, ""] }, regex: "^[^(\\\\[]*" } } } }, fi
  nd: " ", replacement: "" } });
  > }'''
  > new = '''// nameKey: 혼잡도 연결용 비교 이름 — 괄호 앞부분만 남기고 공백 모두 제거, 빈 결과는null (9-6)
  > //   예) "방호정 감입곡류천 (청송 국가지질공원)" → "방호정감입곡류천", "월아산 숲속의 진주" →
  "월아산숲속의진주"
  > //   이름이 괄호로 시작하면 앞 괄호 묶음은 건너뜀 (11-3) 예) "(구) 군산세관 본관" → "군산세관
  본관"
  > function nameKey(f) {
  >   return nz({ $replaceAll: { input: { $arrayElemAt: [{ $getField: { field: "captures",
  >     input: { $regexFind: { input: { $ifNull: [f, ""] },
  >       regex: "^\\\\s*(?:[(\\\\[][^)\\\\]]*[)\\\\]]\\\\s*)*([^(\\\\[]*)" } } } }, 0] }, f
  ind: " ", replacement: "" } });
  > }'''
  > assert s.count(old) == 1, "바꿀 부분을 찾지 못함 (lib.js가 11-2 상태인지 확인)"
  > s = s.replace(old, new)
  > open(p, 'w', encoding='utf-8').write(s)
  > print("nameKey 교체 완료")
  > EOF
# lib.js 의 nameKey 를 바꾼다
[root@db2 ~]# python3 /tmp/p113.py
```

> 「nameKey 교체 완료」 가 나오면 성공

```bash
# 파일을 확인한다
[root@db2 ~]# md5sum lib.js
# 바뀐 함수를 눈으로 확인한다
[root@db2 ~]# sed -n '/^\/\/ nameKey/,/^}/p' lib.js
# 임시 파일을 지우고 소유자를 맞춘다
[root@db2 ~]# rm -f /tmp/p113.py
[root@db2 ~]# chown tourcollect:tourcollect lib.js lib.js.before-113
# 정제를 다시 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/refine_all.js
# 매일 검사를 다시 실행한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/check_daily.js
```

> 「혼잡도 이름·시군구·날짜·집중률 빠짐」 이 0 이고 정상으로 찍히면 성공

### 4) 정기 실행

- 매일 실행 스크립트 daily.sh (① 상세 수집 ② 혼잡도 수집 ③ 정제 ④ 검사)를 만들고, systemd 서비스· 타이머로 하루 두 번(00:10, 12:10) 실행합니다.
- mongosh 비밀번호는 .env 에서 읽어 환경 변수로만 넘기므로 명령줄 · 로그에 남지 않습니다.

```bash
# 수집 폴더로 이동한다
[root@db2 ~]# cd /opt/tour-collector
# 작업 위치를 확인한다
[root@db2 ~]# pwd
# ① 매일 실행 스크립트 /opt/tour-collector/daily.sh 를 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > daily.sh << 'EOF'
  > #!/bin/bash
  > # 11-4 매일 자동 실행 (tourcollect 계정): ① 상세 수집 ② 혼잡도 수집 ③ 정제 ④ 검사
  > # systemd 타이머(tour-collect.timer)가 하루 두 번(00:10, 12:10) 실행
  > # 시험할 때는 JOBS로 수집 작업을 고를 수 있음 (예: JOBS=details) — 기본은 "details congestion"
  > set -u
  > cd /opt/tour-collector || exit 1
  > PY=/opt/tour-collector/venv/bin/python
  > JOBS="${JOBS:-details congestion}"
  >
  > # mongosh 비밀번호: .env에서 읽어 환경 변수로만 넘김 (명령줄·로그에 남지 않음)
  > MONGO_PASSWORD="$($PY -c 'from dotenv import dotenv_values; print(dotenv_values(".env")["MONGO_PASSWORD"])')"
  > export MONGO_PASSWORD
  >
  > fail=0
  > # step: 이름을 찍고 실행, 실패해도 다음 단계는 계속 (실패 여부만 기억)
  > step() {
  >   local name="$1"; shift
  >   echo "== $(date '+%F %T') $name 시작"
  >   if "$@"; then echo "== $(date '+%F %T') $name 끝"; else echo "!! $(date '+%F %T') $nam
  e 실패"; fail=1; fi
  > }
  > # js: tour_writer로 접속해 정제·검사 파일 실행
  > js() {
  >   mongosh --quiet --nodb --eval "db = connect('mongodb://tour_writer:' + encodeURICompon
  ent(process.env.MONGO_PASSWORD) + '@127.0.0.1:27017/tourdb?authSource=tourdb'); load
  ('$1');"
  > }
  >
  > for job in $JOBS; do
  >   step "수집 $job" "$PY" collect.py "$job"
  > done
  > step "정제" js /opt/tour-collector/refine/refine_all.js
  > step "검사" js /opt/tour-collector/refine/check_daily.js
  >
  > echo "== $(date '+%F %T') 전체 끝 (실패 $fail)"
  > exit $fail
  > EOF
# 파일을 확인한다
[root@db2 ~]# md5sum daily.sh
# 소유자와 실행 권한을 준다
[root@db2 ~]# chown tourcollect:tourcollect daily.sh
[root@db2 ~]# chmod 750 daily.sh
```

> tourcollect 만 실행하고 다른 사람은 못 읽는다

```bash
# 문법을 확인한다
[root@db2 ~]# bash -n daily.sh
```

> 아무것도 안 나오면 정상

```bash
# ② 서비스 파일 /etc/systemd/system/tour-collect.service 를 만든다
[root@db2 ~]# cat > /etc/systemd/system/tour-collect.service << 'EOF'
  > [Unit]
  > Description=DB2 tour data daily collect, refine, check (11-4)
  > Wants=network-online.target
  > After=network-online.target mongod.service
  >
  > [Service]
  > Type=oneshot
  > User=tourcollect
  > Group=tourcollect
  > WorkingDirectory=/opt/tour-collector
  > ExecStart=/opt/tour-collector/daily.sh
  > TimeoutStartSec=2h
  > Nice=10
  > EOF
# ③ 타이머 파일 /etc/systemd/system/tour-collect.timer 를 만든다
[root@db2 ~]# cat > /etc/systemd/system/tour-collect.timer << 'EOF'
  > [Unit]
  > Description=Run tour-collect.service at 00:10 and 12:10 every day (11-4)
  >
  > [Timer]
  > OnCalendar=*-*-* 00:10:00
  > OnCalendar=*-*-* 12:10:00
  > Persistent=true
  >
  > [Install]
  > WantedBy=timers.target
  > EOF
# 두 파일을 확인한다
[root@db2 ~]# md5sum /etc/systemd/system/tour-collect.service /etc/systemd/system/tour-collect.timer
# systemd 가 새 파일을 읽게 하고 파일 문법을 검사한다
[root@db2 ~]# systemctl daemon-reload
[root@db2 ~]# systemd-analyze verify /etc/systemd/system/tour-collect.service /etc/systemd/system/tour-collect.timer
```

> 아무것도 안 나오면 정상

```bash
# ④ 시험 실행: 혼잡도는 빼고(JOBS=details) 서비스를 한 번 실행한다
[root@db2 ~]# systemctl set-environment JOBS=details
[root@db2 ~]# systemctl start tour-collect.service
[root@db2 ~]# systemctl unset-environment JOBS
```

> 끝날 때까지 1분 정도 기다린다

```bash
# 서비스 결과를 확인한다
[root@db2 ~]# systemctl status tour-collect.service --no-pager
```

> status=0/SUCCESS 이면 성공

```bash
# 서비스가 찍은 기록을 본다
[root@db2 ~]# journalctl -u tour-collect.service -n 40 --no-pager
# ⑤ 타이머를 켜고(재부팅 후에도 자동) 다음 실행 시각을 확인한다
[root@db2 ~]# systemctl enable --now tour-collect.timer
[root@db2 ~]# systemctl list-timers tour-collect.timer --no-pager
# ⑥ collect_logs 최근 3건을 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // 최근 기록 3건, 한국 시각으로
  > db.collect_logs.find({}, { _id: 0, job: 1, status: 1, started_at: 1, seconds: 1, "result.warn": 1, "result.got": 1 })
  >   .sort({ started_at: -1 }).limit(3)
  >   .forEach(d => print(`${d.started_at.toLocaleString("ko-KR", { timeZone: "Asia/Seoul"
  })} | ${d.job} | ${d.status} | ${d.seconds}초 | ${JSON.stringify(d.result)}`));
  > '
```

> 비밀번호 입력 창에는 직접 정한 비밀번호를 넣는다

## 12. 백업 전략

- tourdb 를 mongodump 로 매일 백업하고, 복원 시험 → 스크립트 → 자동 실행 → 다른 서버(Backend) 복사 → 복원 절차 순서로 갖춥니다.

### 1) 백업 전략 정하기

- (아래 6) · 7) · 8)의 스크립트 · 타이머에 적힌 값: 매일 03:30 실행, 매일 백업 7일치, 일요일 주간백업 28일치(4개), Backend 로 복사.)

### 2) 백업 전용 계정 생성

- backup 역할만 가진 tour_backup 계정을 admin DB 에 만들고, 127.0.0.1 에서만 접속하게 제한합니다.

```bash
# 관리 계정(root)으로 MongoDB 에 접속한다
[root@db2 ~]# mongosh --host 127.0.0.1 -u root -p --authenticationDatabase admin
```

> 비밀번호 입력 창에는 직접 정한 비밀번호를 넣는다

```bash
# admin DB 로 이동한다
test> use admin
# 백업 전용 계정을 만든다
admin> db.createUser({
  >   user: "tour_backup",
  >   pwd: passwordPrompt(),
  >   roles: [{ role: "backup", db: "admin" }],
  >   authenticationRestrictions: [{ clientSource: ["127.0.0.1"] }]
  > })
```

> 비밀번호는 입력 창에서 직접 정한 비밀번호를 넣는다 (명령에 적지 않는다)

```bash
# 만든 계정을 확인한다 (권한 · 접속 제한)
admin> db.getUser("tour_backup", { showAuthenticationRestrictions: true })
# 나간다
admin> exit
# 새 계정으로 로그인해서 권한을 확인하고, 쓰기가 거절되는지 시험한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_backup -p --authenticationDatabase admin --eval '
  > // ① 로그인한 계정과 역할
  > printjson(db.adminCommand({ connectionStatus: 1 }).authInfo);
  > // ② 읽기: tourdb 건수 보기 → 되어야 함
  > print("읽기 places: " + db.getSiblingDB("tourdb").places.estimatedDocumentCount());
  > // ③ 쓰기: 시험 문서 넣기 → 거절되어야 함
  > try { db.getSiblingDB("tourdb").backup_test.insertOne({ x: 1 }); print("쓰기: 넣어짐 (비정상)"); }
  > catch (e) { print("쓰기: 거절됨 — " + e.codeName); }
  > '
```

> 읽기는 건수가 나오고, 쓰기는 「거절됨」 이면 성공

### 3) 접속 설정 파일 및 백업 폴더

```bash
# 위치를 확인한다
[root@db2 ~]# pwd
# ① 백업 계정 비밀번호 파일 /root/.mongodump.yaml 을 만든다
[root@db2 ~]# cat > /root/.mongodump.yaml << 'EOF'
  > password: "직접 정한 비밀번호"
  > EOF
```

> 비밀번호에 # 이 들어가면 반드시 큰따옴표로 감싼다

```bash
# root 만 읽을 수 있게 한다
[root@db2 ~]# chmod 600 /root/.mongodump.yaml
# 권한 · 내용을 확인한다
[root@db2 ~]# ls -l /root/.mongodump.yaml
[root@db2 ~]# cat /root/.mongodump.yaml
```

> -rw------- root root 이고 내용이 한 줄이면 성공

```bash
# ② 백업 폴더(매일 · 주간)를 만들고 root 만 접근하게 한다
[root@db2 ~]# mkdir -p /var/backups/mongodb/daily /var/backups/mongodb/weekly
[root@db2 ~]# chmod 700 /var/backups/mongodb /var/backups/mongodb/daily /var/backups/mongodb/weekly
# 폴더 권한을 확인한다
[root@db2 ~]# ls -ld /var/backups/mongodb /var/backups/mongodb/*
# ③ 설정 파일이 실제로 동작하는지 본다: 작은 컬렉션 하나를 덤프해 버려 본다
[root@db2 ~]# mongodump --config=/root/.mongodump.yaml --host=127.0.0.1 --username=tour_backup --authenticationDatabase=admin \
  >   --db=tourdb --collection=collect_logs --archive=/dev/null
```

> 비밀번호를 묻지 않으면 성공

### 4) 수동 백업

```bash
# 자동 수집이 끝났는지 확인한다
[root@db2 ~]# systemctl is-active tour-collect.service
```

> inactive 여야 한다 (activating 이면 몇 분 뒤 다시)

```bash
# 백업 폴더로 이동한다
[root@db2 ~]# cd /var/backups/mongodb/daily
# 위치를 확인한다
[root@db2 ~]# pwd
# 파일 이름에 쓸 시각을 변수에 담는다 (예: 20261111_0035)
[root@db2 ~]# TS=$(date +%Y%m%d_%H%M); echo $TS
# ① tourdb 전체를 백업한다: 데이터 + 인덱스 + tourdb 계정, gzip 압축 파일 하나 (걸린 시간도 표시)
[root@db2 ~]# time mongodump --config=/root/.mongodump.yaml --host=127.0.0.1 --username=tour_backup --authenticationDatabase=admin \
  >   --db=tourdb --dumpDbUsersAndRoles --gzip --archive=tourdb_${TS}.archive.gz
# ② 설정 · 코드를 묶는다 (venv · logs · 캐시 제외, .env 포함)
[root@db2 ~]# tar --exclude=/opt/tour-collector/venv --exclude=/opt/tour-collector/logs --exclude='__pycache__' \
  >   -czf conf_${TS}.tar.gz \
  >   /etc/mongod.conf /etc/yum.repos.d/mongodb-org-8.0.repo /etc/sysctl.d/90-mongodb.conf \
  >   /etc/systemd/system/enable-transparent-huge-pages.service \
  >   /etc/systemd/system/tour-collect.service /etc/systemd/system/tour-collect.timer \
  >   /opt/tour-collector
# ③ 만들어진 파일과 크기를 본다
[root@db2 ~]# ls -lh
# ④ 압축 파일이 깨지지 않았는지 확인한다
[root@db2 ~]# gzip -t tourdb_${TS}.archive.gz conf_${TS}.tar.gz
```

> 아무것도 안 나오면 정상

```bash
# ⑤ 설정 묶음 안에 무엇이 들었는지 앞부분과 전체 파일 수를 본다
[root@db2 ~]# tar -tzf conf_${TS}.tar.gz | head -20
[root@db2 ~]# tar -tzf conf_${TS}.tar.gz | wc -l
# ⑥ 파일 지문을 같은 폴더에 저장한다 (8)에서 복사본과 비교용)
[root@db2 ~]# sha256sum tourdb_${TS}.archive.gz conf_${TS}.tar.gz | tee SHA256SUMS_${TS}
```

### 5) 복원 시험

- 운영 tourdb 는 건드리지 않고, 다른 이름의 DB(tourdb_restore_test)로 복원해 건수 · 인덱스를 비교한 뒤 시험 DB 를 지웁니다.

```bash
# 위치를 확인한다
[root@db2 ~]# pwd
# ① 다른 이름의 DB 로 복원한다 (걸린 시간 표시)
[root@db2 ~]# time mongorestore --host=127.0.0.1 --username=root --authenticationDatabase=admin \
  >   --gzip --archive=tourdb_20261111_0014.archive.gz \
  >   --nsFrom='tourdb.*' --nsTo='tourdb_restore_test.*'
```

> 비밀번호 입력 창에는 직접 정한 비밀번호를 넣는다. 파일 이름의 시각은 4)에서 만든 백업의 것으로바꾼다

```bash
# ② 건수 · 인덱스를 비교한 뒤 시험 DB 를 삭제한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u root -p --authenticationDatabase admin --eval '
  > const r = db.getSiblingDB("tourdb_restore_test"), live = db.getSiblingDB("tourdb");
  > // 12-4 mongodump 출력의 건수 (백업 순간)
  > const expect = { places: 12560, raw_places: 12560, place_congestion: 223350, raw_congestion: 230795,
  >   raw_details: 2483, festivals: 878, raw_festivals: 878, raw_ldong_codes: 285, collect_l
  ogs: 11 };
  > let bad = 0;
  > print("== 건수 (복원 / 백업 순간) | 인덱스 (복원 / 운영)");
  > Object.entries(expect).forEach(([c, n]) => {
  >   const got = r[c].countDocuments({});
  >   const ri = r[c].getIndexes().map(i => i.name).sort().join(","), li = live[c].getIndexe
  s().map(i => i.name).sort().join(",");
  >   const ok = got === n && ri === li; if (!ok) bad++;
  >   print(` ${ok ? "같음" : "다름"} | ${c.padEnd(17)} ${String(got).padStart(7)} / ${Stri
  ng(n).padStart(7)} | 인덱스 ${r[c].getIndexes().length} / ${live[c].getIndexes().length}
  `);
  > });
  > // 문서 하나 내용 확인: 경복궁 이름·좌표·혼잡도 연결
  > const p = r.places.findOne({ _id: "126508" }, { name: 1, sigungu: 1, lat: 1, lng: 1 });
  > print(`== 문서 확인: ${p.name} / ${p.sigungu} / ${p.lat}, ${p.lng} / 혼잡도 ${r.place_congestion.countDocuments({ place_id: "126508" })}행`);
  > print(`== 결과: 컬렉션 ${Object.keys(expect).length}개 중 다름 ${bad}개`);
  > // 시험 DB 삭제
  > printjson(r.dropDatabase());
  > print("남은 DB: " + db.adminCommand({ listDatabases: 1, nameOnly: true }).databases.map(d => d.name).join(", "));
  > '
```

> 「컬렉션 9개 중 다름 0개」 이면 성공. expect 의 건수는 백업 순간(12-4 mongodump 출력)의 값이라,다시 할 때는 그때 출력으로 바꾼다

### 6) 백업 스크립트

- /usr/local/sbin/tour-backup.sh 는 root 로 실행하는 백업 스크립트입니다.
- root 소유로 두어 tourcollect 가 고칠 수 없게 합니다.
- 본문이 60줄을 넘어 전문은 싣지 않았습니다.
- 설정 값 : 백업 위치 /var/backups/mongodb (daily · weekly), 매일 백업 7일치(KEEP_DAILY=7), 주간 백업 28일치 · 4개(KEEP_WEEKLY=28), umask 077 로 새 파일은 root 만 읽기 · 쓰기
- 시작 전 : 수집(tour-collect.service)이 돌고 있으면 끝날 때까지 기다림(최대 60분) — 쓰는 중에 백업하지 않기 위해
- ① tourdb 전체 mongodump : 데이터 + 인덱스 + tourdb 계정, gzip 파일 하나(tourdb_시
각.archive.gz). 비밀번호는 /root/.mongodump.yaml, tmp.agg_out 으로 시작하는 임시 컬렉션은 제외

- ② 설정 · 코드 tar (conf_시각.tar.gz) : 있는 파일만, venv · logs · mongosh 기록 · 캐시 제외,.env 포함
- ③ 압축 검사(gzip -t) + 지문(SHA256SUMS_시각)
- ④ 일요일이면 주간 보관에도 한 벌(하드 링크라 디스크를 더 쓰지 않음)
- ⑤ 오래된 백업 정리 — 성공했을 때만(실패한 날 지우면 남는 백업이 줄어듦)
- ⑥ collect_logs 에 기록(job: backup) — 파일 이름 · 크기 · 컬렉션별 건수 · 보관 개수

```bash
# 스크립트 폴더로 이동한다
[root@db2 ~]# cd /usr/local/sbin
# 위치를 확인한다
[root@db2 ~]# pwd
# 백업 스크립트 /usr/local/sbin/tour-backup.sh 를 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > tour-backup.sh << 'EOF'
  > (본문 생략 — 위 단계 목록)
  > EOF
# 파일을 확인한다
[root@db2 ~]# md5sum tour-backup.sh
# root 만 읽고 실행하게 한다 (700)
[root@db2 ~]# chown root:root tour-backup.sh
[root@db2 ~]# chmod 700 tour-backup.sh
[root@db2 ~]# ls -l tour-backup.sh
# 문법을 확인한다
[root@db2 ~]# bash -n tour-backup.sh
```

> 아무것도 안 나오면 정상

### 7) 자동실행

```bash
# systemd 폴더로 이동한다
[root@db2 ~]# cd /etc/systemd/system
# 위치를 확인한다
[root@db2 ~]# pwd
# ① 백업 서비스 파일 /etc/systemd/system/tour-backup.service 를 만든다
[root@db2 ~]# cat > tour-backup.service << 'EOF'
  > [Unit]
  > Description=DB2 tourdb daily backup (12-7)
  > After=mongod.service
  > Requires=mongod.service
  >
  > [Service]
  > Type=oneshot
  > ExecStart=/usr/local/sbin/tour-backup.sh
  > TimeoutStartSec=2h
  > Nice=10
  > IOSchedulingClass=idle
  > EOF
# ② 백업 타이머 파일 /etc/systemd/system/tour-backup.timer 를 만든다 (매일 03:30)
[root@db2 ~]# cat > tour-backup.timer << 'EOF'
  > [Unit]
  > Description=Run tour-backup.service at 03:30 every day (12-7)
  >
  > [Timer]
  > OnCalendar=*-*-* 03:30:00
  > Persistent=true
  >
  > [Install]
  > WantedBy=timers.target
  > EOF
# 두 파일을 확인한다
[root@db2 ~]# md5sum tour-backup.service tour-backup.timer
# systemd 가 새 파일을 읽게 하고 문법을 검사한다
[root@db2 ~]# systemctl daemon-reload
[root@db2 ~]# systemd-analyze verify tour-backup.service tour-backup.timer
```

> 아무것도 안 나오면 정상

```bash
# ③ 시험 실행: 서비스로 한 번 돌려 본다 (1분 안에 끝남)
[root@db2 ~]# systemctl start tour-backup.service
# 결과를 확인한다
[root@db2 ~]# systemctl status tour-backup.service --no-pager
[root@db2 ~]# journalctl -u tour-backup.service -n 8 --no-pager
```

> Deactivated successfully 가 보이면 성공

```bash
# ④ 타이머를 켜고(재부팅 후에도 자동) 수집 · 백업 타이머의 다음 실행 시각을 본다
[root@db2 ~]# systemctl enable --now tour-backup.timer
[root@db2 ~]# systemctl list-timers 'tour-*' --no-pager
# ⑤ collect_logs 의 backup 기록을 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb --eval '
  > // backup 기록만, 최근 순
  > db.collect_logs.find({ job: "backup" }).sort({ started_at: -1 }).limit(3)
  >   .forEach(d => print(`${d.started_at.toLocaleString("ko-KR", { timeZone: "Asia/Seoul"
  })} | ${d.status} | ${d.result.file} | ${(d.result.size_bytes / 1048576).toFixed(1)}MB |
  컬렉션 ${Object.keys(d.result.collections).length}개 | 보관 ${d.result.kept_daily}/${d.result.kept_weekly}`));
  > '
```

> 비밀번호 입력 창에는 직접 정한 비밀번호를 넣는다

### 8) 다른 서버로 복사

- DB2 의 백업을 Backend(10.10.56.101)의 받는 계정 db2bak 으로 복사합니다.
- 백업 전용 SSH 키를 쓰고, Backend 쪽은 DB2(.103)에서만 · 터미널과 포워딩 없이 받게 제한합니다.

```bash
# --- DB2: 백업 전용 SSH 키 만들기 ---
# 서버를 확인한다
[root@db2 ~]# hostname; whoami
# .ssh 폴더를 준비한다 (없으면 만들고 root 만)
[root@db2 ~]# mkdir -p /root/.ssh && chmod 700 /root/.ssh
# 백업 전용 키를 만든다 (자동 복사용이라 암호 없음)
[root@db2 ~]# ssh-keygen -t ed25519 -f /root/.ssh/db2backup_ed25519 -N "" -C "db2-backup"
# 만들어진 키를 확인한다
[root@db2 ~]# ls -l /root/.ssh/db2backup_ed25519*
```

> 비밀 키 600, 공개 키 644 이면 성공

```bash
# DB2 에서 나와 Backend 로 간다
[root@db2 ~]# exit
# --- Backend: 받는 계정 + 공개 키 등록 ---
# 서버를 확인한다
[root@backend ~]# hostname; whoami
```

> backendserver 여야 한다

```bash
# 받는 계정을 만든다 (홈 폴더 생성, 비밀번호 잠금 → 키로만 접속)
[root@backend ~]# useradd -m -c "DB2 backup receiver" db2bak
[root@backend ~]# passwd -l db2bak
# 받는 폴더와 .ssh 폴더를 만든다 (db2bak 만)
[root@backend ~]# install -d -m 700 -o db2bak -g db2bak /home/db2bak/backups /home/db2bak/.ssh
# DB2 의 공개 키를 직접 가져온다
[root@backend ~]# PUB=$(ssh root@10.10.56.103 cat /root/.ssh/db2backup_ed25519.pub); echo"$PUB"
```

> DB2 root 비밀번호를 물으면 직접 정한 비밀번호를 넣는다

```bash
# 공개 키를 등록한다: DB2(.103)에서만, 터미널 · 포워딩 금지
[root@backend ~]# echo "from=\"10.10.56.103\",restrict $PUB" > /home/db2bak/.ssh/authorized_keys
[root@backend ~]# chown db2bak:db2bak /home/db2bak/.ssh/authorized_keys
[root@backend ~]# chmod 600 /home/db2bak/.ssh/authorized_keys
# SELinux 라벨을 맞춘다 (sshd 가 키 파일을 읽을 수 있게)
[root@backend ~]# restorecon -Rv /home/db2bak/.ssh
# 확인한다
[root@backend ~]# cat /home/db2bak/.ssh/authorized_keys
[root@backend ~]# ls -la /home/db2bak /home/db2bak/.ssh
# 다시 DB2 로 간다
[root@backend ~]# ssh root@10.10.56.103
```

> DB2 root 비밀번호를 물으면 직접 정한 비밀번호를 넣는다

```bash
# --- DB2: 복사 ---
# 서버를 확인한다
[root@db2 ~]# hostname; whoami
# Backend 의 호스트 키를 미리 등록한다 (자동 실행 때 yes/no 질문이 나오지 않게)
[root@db2 ~]# ssh-keyscan -t ed25519 10.10.56.101 >> /root/.ssh/known_hosts 2>/dev/null
[root@db2 ~]# ssh-keygen -F 10.10.56.101 | head -2
# 키로 접속되는지 본다
[root@db2 ~]# ssh -i /root/.ssh/db2backup_ed25519 -o BatchMode=yes db2bak@10.10.56.101 'hostname; whoami; ls -ld backups'
```

> 비밀번호를 묻지 않으면 성공 (BatchMode 는 묻는 대신 실패시킨다)

```bash
# 백업 폴더로 이동한다
[root@db2 ~]# cd /var/backups/mongodb/daily
# 위치를 확인한다
[root@db2 ~]# pwd
# 00:27 백업을 손으로 복사한다 (DB 파일 + 지문 파일)
[root@db2 ~]# scp -i /root/.ssh/db2backup_ed25519 -o BatchMode=yes \
  >   tourdb_20261111_0027.archive.gz SHA256SUMS_20261111_0027 db2bak@10.10.56.101:backup
  s/
# Backend 에서 지문을 확인한다 (DB 파일 한 줄만 검사)
[root@db2 ~]# ssh -i /root/.ssh/db2backup_ed25519 -o BatchMode=yes db2bak@10.10.56.101 \
  >   'cd backups && grep tourdb_ SHA256SUMS_20261111_0027 | sha256sum -c - && ls -l'
```

> 파일 이름 뒤에 OK 가 나오면 성공

- 이어서 백업 스크립트에 복사 단계를 넣어 다시 만듭니다.
- 6)의 판에서 바뀐 곳은 아래와 같습니다.
- .env(API 키 · 비밀번호)는 설정 묶음에서 빼고 env_시각 파일로 따로 한 부 보관 — DB2 안에만 두고Backend 로 보내지 않음
- ⑤ Backend 로 복사(DB 파일 · 설정 묶음 · 지문) → Backend 에서 지문 확인 → Backend 의 7일 지난파일 정리. 받는 곳 db2bak@10.10.56.101:backups, 키 /root/.ssh/db2backup_ed25519
- 복사가 실패해도 DB2 백업은 남아 있으므로 status 는 warn (error 아님)
- ⑥ 오래된 백업 정리 ⑦ collect_logs 기록 — result 에 remote(ok / fail / skip) 추가

```bash
# 스크립트 폴더로 이동한다
[root@db2 ~]# cd /usr/local/sbin
# 위치를 확인한다
[root@db2 ~]# pwd
# 바꾸기 전 스크립트를 백업한다
[root@db2 ~]# cp -p tour-backup.sh /root/backup/tour-backup.sh.before-128
# 백업 스크립트를 다시 만든다 (EOF 까지 한 번에 붙여 넣기)
[root@db2 ~]# cat > tour-backup.sh << 'EOF'
  > (본문 생략 — 위 바뀐 곳 목록)
  > EOF
# 파일을 확인한다
[root@db2 ~]# md5sum tour-backup.sh
# root 만 읽고 실행하게 하고(700) 문법을 확인한다
[root@db2 ~]# chown root:root tour-backup.sh
[root@db2 ~]# chmod 700 tour-backup.sh
[root@db2 ~]# bash -n tour-backup.sh
```

> 아무것도 안 나오면 정상

```bash
# 서비스로 한 번 실행한다 (자동 실행과 같은 방식)
[root@db2 ~]# systemctl start tour-backup.service
[root@db2 ~]# journalctl -u tour-backup.service -n 12 --no-pager
# DB2 쪽 파일을 본다
[root@db2 ~]# ls -l /var/backups/mongodb/daily
[root@db2 ~]# tar -tzf $(ls -t /var/backups/mongodb/daily/conf_*.tar.gz | head -1) | grep -c'\.env$'
```

> 새 시각의 env_ 파일이 생기고, 새 conf_ 묶음에는 .env 가 없어야 한다 (grep 결과 0)

```bash
# Backend 쪽 파일을 본다
[root@db2 ~]# ssh -i /root/.ssh/db2backup_ed25519 -o BatchMode=yes db2bak@10.10.56.101 'ls-l backups'
```

### 9) 복원 절차서

- 아래는 운영 tourdb 를 백업에서 되살리는 순서입니다.
- YYYYMMDD_HHMM 자리에는 고른 백업의 시각을 넣습니다.

```bash
# ① 자동 실행(수집 · 백업)을 멈춘다 — 복원 중에 끼어들지 않게
[root@db2 ~]# systemctl stop tour-collect.timer tour-backup.timer
# 도는 중인 작업이 없는지 확인한다
[root@db2 ~]# systemctl show -p ActiveState --value tour-collect.service tour-backup.service
```

> 둘 다 inactive 여야 한다

```bash
# ② 백업 폴더로 이동한다
[root@db2 ~]# cd /var/backups/mongodb/daily
# 위치를 확인한다
[root@db2 ~]# pwd
# 쓸 백업을 고른다 (최근 순 3개)
[root@db2 ~]# ls -t tourdb_*.archive.gz | head -3
# 고른 백업의 지문을 확인한다 (파일이 깨지지 않았는지)
[root@db2 ~]# sha256sum -c SHA256SUMS_YYYYMMDD_HHMM
# ③ 지금 상태도 한 번 백업한다 (복원이 잘못돼도 되돌아올 수 있게)
[root@db2 ~]# /usr/local/sbin/tour-backup.sh
# ④ tourdb 전체를 복원한다: 컬렉션마다 지우고 다시 넣음, 인덱스도 다시 만듦
[root@db2 ~]# time mongorestore --host=127.0.0.1 --username=root --authenticationDatabase=admin \
  >   --gzip --archive=tourdb_YYYYMMDD_HHMM.archive.gz --nsInclude='tourdb.*' --drop
```

> database-tools 는 -p 없이 --username 만 주면 비밀번호를 묻는다. 직접 정한 비밀번호를 넣는다

```bash
# ⑤ 매일 검사로 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /opt/tour-collector/refine/check_daily.js
```

> 비밀번호 입력 창에는 직접 정한 비밀번호를 넣는다

```bash
# ⑥ 자동 실행을 다시 켠다
[root@db2 ~]# systemctl start tour-collect.timer tour-backup.timer
```

