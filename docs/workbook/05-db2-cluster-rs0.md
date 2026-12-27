# DB2 Cluster · rs0

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

- 기준: Rocky Linux 10.2.

## 0. 이 파트로 만드는 것

- MongoDB 한 대(DB2)를 서버 세 대의 복제본 세트(Replica Set) rs0 으로 바꿉니다.
- 평소에는 DB2 가 PRIMARY 이고, DB2 가 멈추면 rs2 · rs3 중 하나가 PRIMARY 를 넘겨받습니다.
- 수집 · 백업 스크립트와 Backend(FastAPI)의 접속 주소도 세 서버 주소로 바꿉니다.

```text
서버     호스트 이름                           IP               역할
DB2    dbserver2.cloud.com (dbserver2   10.10.56.103   rs0 멤버 · priority 2 (평소 PRIMARY)
       · db2)
rs2    dbserver2rs2.cloud.com (dbserv   10.10.56.104   rs0 멤버 · priority 1 (SECONDARY)
       er2rs2)
rs3    dbserver2rs3.cloud.com (dbserv   10.10.56.105   rs0 멤버 · priority 1 (SECONDARY)
       er2rs3)
Backen backendserver.cloud.com          이 장에 적혀 있지       세트 주소로 접속하는 쪽 · 다른 서버로 건너
d                                       않음               가는 출발점
```

13-1. 구성 및 결정 및 자원 확인

13-2. 사전준비

- DB2 에서 합니다.
- 클러스터로 바꾸기 전에 백업을 한 번 뜨고, 자동 실행을 멈춘 뒤 DB2 를 끕니다.

```bash
# 서버를 확인한다
[root@db2 ~]# hostname; whoami
# 자동 수집 · 백업이 지금 돌고 있지 않은지 본다
[root@db2 ~]# systemctl show -p ActiveState --value tour-collect.service tour-backup.service
```

> 둘 다 inactive 이면 진행

```bash
# 클러스터 직전 백업을 1회 뜬다
[root@db2 ~]# /usr/local/sbin/tour-backup.sh; echo "종료 코드: $?"
```

> 백업 파일은 Backend 에도 복사된다

```bash
# (선택) 단일 서버 기준 측정 — 앞에서 /root/bench_22.js 를 만들었을 때만
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 -u tour_writer -p --authenticationDatabase tourdb tourdb /root/bench_22.js | tee /root/bench_22_before_cluster.md
```

> 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# 자동 실행을 잠시 멈춘다
[root@db2 ~]# systemctl stop tour-collect.timer tour-backup.timer
[root@db2 ~]# systemctl list-timers 'tour-*' --no-pager
```

> disable 이 아니다. 재부팅하면 다시 켜지므로 스크립트 변경 전에는 재부팅 주의

```bash
# DB2 를 끈다
[root@db2 ~]# shutdown -h now
```

> 13-3 에서 이 꺼진 상태로 복제한다.

13-3. VM 생성

13-4. host 및 방화벽 설정

- DB2 → rs2 → (rs3) → Backend 순서로 /etc/hosts 에 새 서버 두 줄을 넣고, MongoDB 서버 세 대끼리27017 포트를 엽니다.
- Backend 는 /etc/hosts 만 바꿉니다.

```bash
# ── DB2 ──
# 서버와 MongoDB 상태를 확인한다
[root@db2 ~]# hostname; systemctl is-active mongod
```

> dbserver2.cloud.com / active 이면 진행

```bash
# /etc/hosts 를 바꾸기 전에 백업한다
[root@db2 ~]# mkdir -p /root/backup/hosts && cp -p /etc/hosts /root/backup/hosts/hosts.before-13-4
# 새 서버 두 줄을 추가한다 (이미 있으면 그대로 둔다)
[root@db2 ~]# grep -q "^10.10.56.104 " /etc/hosts || echo "10.10.56.104   dbserver2rs2.cl
oud.com dbserver2rs2" >> /etc/hosts
[root@db2 ~]# grep -q "^10.10.56.105 " /etc/hosts || echo "10.10.56.105   dbserver2rs3.cl
oud.com dbserver2rs3" >> /etc/hosts
# 들어갔는지 확인한다
[root@db2 ~]# grep "10.10.56.10[345]" /etc/hosts
[root@db2 ~]# getent hosts dbserver2 dbserver2rs2 dbserver2rs3
# 방화벽 설정을 바꾸기 전에 백업한다
[root@db2 ~]# mkdir -p /root/backup/firewalld && cp -p /etc/firewalld/zones/public.xml /root/backup/firewalld/public.xml.before-13-4
# MongoDB 서버 세 대끼리 27017 을 허용한다
[root@db2 ~]# for ip in 103 104 105; do
  firewall-cmd --permanent --add-rich-rule="rule family=\"ipv4\" source address=\"10.10.56.$ip\" port port=\"27017\" protocol=\"tcp\" accept"done
```

> 기존 .101 허용은 그대로 둔다

```bash
# 적용하고 확인한다
[root@db2 ~]# firewall-cmd --reload
[root@db2 ~]# firewall-cmd --list-rich-rules
# 이름으로 rs2 · rs3 에 닿는지 본다
[root@db2 ~]# ping -c 1 dbserver2rs2 | head -2
[root@db2 ~]# ping -c 1 dbserver2rs3 | head -2
# Backend 로 돌아간다
[root@db2 ~]# exit
# ── rs2 ──
# Backend 에서 rs2 로 접속한다
[root@backend ~]# ssh root@10.10.56.104
# 서버를 확인한다
[root@rs2 ~]# hostname
```

> dbserver2rs2.cloud.com 이면 진행

```bash
# /etc/hosts 를 백업한다 (이미 있으면 건너뛴다)
[root@rs2 ~]# mkdir -p /root/backup/hosts && { [ -e /root/backup/hosts/hosts.before-13-4 ] || \cp -p /etc/hosts /root/backup/hosts/hosts.before-13-4; }
# 새 서버 두 줄을 추가한다 (이미 있으면 그대로 둔다)
[root@rs2 ~]# grep -q "^10.10.56.104 " /etc/hosts || echo "10.10.56.104   dbserver2rs2.cl
oud.com dbserver2rs2" >> /etc/hosts
[root@rs2 ~]# grep -q "^10.10.56.105 " /etc/hosts || echo "10.10.56.105   dbserver2rs3.cl
oud.com dbserver2rs3" >> /etc/hosts
# 들어갔는지 확인한다
[root@rs2 ~]# grep "10.10.56.10[345]" /etc/hosts
[root@rs2 ~]# getent hosts dbserver2 dbserver2rs2 dbserver2rs3
# 방화벽 설정을 백업한다 (이미 있으면 건너뛴다)
[root@rs2 ~]# mkdir -p /root/backup/firewalld && { [ -e /root/backup/firewalld/public.xml.before-13-4 ] || \cp -p /etc/firewalld/zones/public.xml /root/backup/firewalld/public.xml.before-13-4; }
# MongoDB 서버 세 대끼리 27017 을 허용한다
[root@rs2 ~]# for ip in 103 104 105; do
  firewall-cmd --permanent --add-rich-rule="rule family=\"ipv4\" source address=\"10.10.56.$ip\" port port=\"27017\" protocol=\"tcp\" accept"done
```

> 기존 .101 허용은 그대로 둔다

```bash
# 적용하고 확인한다
[root@rs2 ~]# firewall-cmd --reload
[root@rs2 ~]# firewall-cmd --list-rich-rules
# 이름으로 DB2 · rs3 에 닿는지 본다
[root@rs2 ~]# ping -c 1 dbserver2 | head -2
[root@rs2 ~]# ping -c 1 dbserver2rs3 | head -2
# Backend 로 돌아간다
[root@rs2 ~]# exit
# ── rs3 ──
[root@rs3 ~]# exit
[root@db2 ~]# exit
# ── Backend (/etc/hosts 만, 방화벽은 바꾸지 않는다) ──
# 서버를 확인한다
[root@backend ~]# hostname
```

> backendserver.cloud.com 이어야 한다

```bash
# /etc/hosts 를 백업한다 (이미 있으면 건너뛴다)
[root@backend ~]# mkdir -p /root/backup/hosts && { [ -e /root/backup/hosts/hosts.before-13-4] || \cp -p /etc/hosts /root/backup/hosts/hosts.before-13-4; }
# 새 서버 두 줄을 추가한다 (이미 있으면 그대로 둔다)
[root@backend ~]# grep -q "^10.10.56.104 " /etc/hosts || echo "10.10.56.104    dbserver2rs
2.cloud.com dbserver2rs2" >> /etc/hosts
[root@backend ~]# grep -q "^10.10.56.105 " /etc/hosts || echo "10.10.56.105    dbserver2rs
3.cloud.com dbserver2rs3" >> /etc/hosts
# 들어갔는지 확인한다
[root@backend ~]# grep "10.10.56.10[345]" /etc/hosts
[root@backend ~]# getent hosts dbserver2 dbserver2rs2 dbserver2rs3
# .103 줄을 다른 서버와 같은 모양으로 맞춘다
[root@backend ~]# sed -i 's/^192\.168\.56\.103 .*/10.10.56.103     dbserver2.cloud.com dbserv
er2 db2/' /etc/hosts
```

> 기존 짧은 이름 db2 도 남긴다

```bash
# 세 줄이 있는지 확인한다
[root@backend ~]# grep "10.10.56.10[345]" /etc/hosts
# 세 이름과 기존 짧은 이름 db2 가 모두 찾아지는지 본다
[root@backend ~]# getent hosts dbserver2.cloud.com dbserver2rs2.cloud.com dbserver2rs3.cloud.com db2
# Backend 가 지금 DB2 에 쓰는 주소를 본다
[root@backend ~]# grep -i "^MONGO_HOST" /opt/tour-backend/.env
```

> db2 또는 IP 이면 그대로 동작한다

13-5. keyFile 설정

- 세트 멤버끼리 서로를 확인하는 keyFile 을 DB2 에서 만들어 rs2 · rs3 에 복사합니다.
- 세 서버의 파일 내용(openssl 로 만든 키 내용)이 같아야 합니다.

```bash
# ── DB2 ──
# keyFile 을 만든다 (이미 있으면 만들지 않는다)
[root@db2 ~]# [ -e /etc/mongod.key ] && echo "이미 있음 - 생성 건너뜀" || openssl rand -base64756 > /etc/mongod.key
```

> 실수로 덮어쓰는 것을 막는다

```bash
# mongod 만 읽을 수 있게 소유자 mongod, 권한 400 으로 맞춘다
[root@db2 ~]# chown mongod:mongod /etc/mongod.key
[root@db2 ~]# chmod 400 /etc/mongod.key
# SELinux 보안 문맥을 /etc 기본값으로 맞춘다
[root@db2 ~]# restorecon -v /etc/mongod.key
# 권한 · 소유자 · SELinux 문맥을 확인한다
[root@db2 ~]# ls -lZ /etc/mongod.key
# 내용 지문(md5)을 본다
[root@db2 ~]# md5sum /etc/mongod.key
```

> rs2 · rs3 와 비교할 값이다

```bash
# rs2 로 복사한다
[root@db2 ~]# scp -p /etc/mongod.key root@10.10.56.104:/etc/mongod.key
```

> root 비밀번호를 입력한다. 처음이면 yes 입력

```bash
# rs3 로 복사한다
[root@db2 ~]# scp -p /etc/mongod.key root@10.10.56.105:/etc/mongod.key
# ── rs2 ──
# 복사된 파일의 소유자를 mongod 로 바꾼다
[root@rs2 ~]# chown mongod:mongod /etc/mongod.key
```

> scp 로 받으면 root 소유다

```bash
# 권한을 400 으로 맞춘다
[root@rs2 ~]# chmod 400 /etc/mongod.key
# SELinux 보안 문맥을 맞춘다
[root@rs2 ~]# restorecon -v /etc/mongod.key
# 권한 · 소유자 · SELinux 문맥을 확인한다
[root@rs2 ~]# ls -lZ /etc/mongod.key
# 내용 지문을 본다
[root@rs2 ~]# md5sum /etc/mongod.key
```

> DB2 의 md5 와 같으면 성공

```bash
# ── rs3 ──
# DB2 에서 rs3 로 접속한다
[root@db2 ~]# ssh root@10.10.56.105
# 복사된 파일의 소유자를 mongod 로 바꾼다
[root@rs3 ~]# chown mongod:mongod /etc/mongod.key
# 권한을 400 으로 맞춘다
[root@rs3 ~]# chmod 400 /etc/mongod.key
# SELinux 보안 문맥을 맞춘다
[root@rs3 ~]# restorecon -v /etc/mongod.key
# 권한 · 소유자 · SELinux 타입(etc_t)을 확인한다
[root@rs3 ~]# ls -lZ /etc/mongod.key
# 내용 지문을 본다
[root@rs3 ~]# md5sum /etc/mongod.key
```

> DB2 에서 나온 md5 값과 같으면 성공

13-6. 복제 설정

- 세 서버의 /etc/mongod.conf 에 keyFile 과 세트 이름(rs0)을 넣습니다.
- rs2 → rs3 → DB2 순서이고, DB2 는 재시작하는 동안 검색이 잠깐 멈춥니다.

```bash
# ── rs2 ──
# 설정 파일을 백업한다 (이미 있으면 건너뛴다)
[root@rs2 ~]# [ -e /etc/mongod.conf.before-137 ] || \cp -p /etc/mongod.conf /etc/mongod.conf.before-137
```

> \cp 는 cp -i 질문을 막는다

```bash
# security: 가 주석(#security:)이면 주석을 푼다
[root@rs2 ~]# grep -q '^security:' /etc/mongod.conf || sed -i 's/^#security:/security:/' /etc/mongod.conf
# 로그인 필요 설정이 없으면 security: 아래에 추가한다
[root@rs2 ~]# grep -q '^ *authorization:' /etc/mongod.conf || sed -i '/^security:/a\    author
ization: enabled' /etc/mongod.conf
# keyFile 줄이 없으면 security: 아래에 추가한다
[root@rs2 ~]# grep -q '^ *keyFile:' /etc/mongod.conf || sed -i '/^security:/a\   keyFile: /et
c/mongod.key' /etc/mongod.conf
# replication: 이 주석(#replication:)이면 주석을 푼다
[root@rs2 ~]# grep -q '^replication:' /etc/mongod.conf || sed -i 's/^#replication:/replication:/' /etc/mongod.conf
# 세트 이름이 없으면 replication: 아래에 추가한다
[root@rs2 ~]# grep -q '^ *replSetName:' /etc/mongod.conf || sed -i '/^replication:/a\   replS
etName: rs0' /etc/mongod.conf
# net(bindIp) · security · replication 블록을 확인한다
[root@rs2 ~]# grep -nA3 -E '^(net|security|replication):' /etc/mongod.conf
# 데이터 폴더를 확인한다
[root@rs2 ~]# ls -ld /var/lib/mongo
[root@rs2 ~]# ls -A /var/lib/mongo | wc -l
```

> 소유자는 mongod, 안은 비어 있어야 한다 (0)

```bash
# mongod 를 켜고 부팅 때 자동으로 시작하게 한다
[root@rs2 ~]# systemctl enable --now mongod
# 상태를 확인한다
[root@rs2 ~]# systemctl is-active mongod
[root@rs2 ~]# ss -ltn | grep 27017
# 세트 멤버로 시작했는지 확인한다
[root@rs2 ~]# mongosh --quiet --host 127.0.0.1 --eval 'const h=db.hello(); print(h.isreplicaset, "|", h.info)'
```

> 아직 rs.initiate 전이라 「설정 없음」이 정상

```bash
# ── rs3 ──
```

> rs2 와 똑같은 명령을 rs3 에서 처음부터 끝까지 한 번 더 친다. 프롬프트가 [root@rs3 ~]# 인지 확인

```bash
# ── DB2 ──
# 자동 실행이 꺼져 있는지 확인한다
[root@db2 ~]# systemctl is-active tour-collect.timer tour-backup.timer
```

> 둘 다 inactive 여야 한다

```bash
# 수집 · 백업이 지금 돌고 있지 않은지 본다
[root@db2 ~]# systemctl show -p ActiveState --value tour-collect.service tour-backup.service
```

> 둘 다 inactive 여야 한다

```bash
# 설정 파일을 백업한다 (이미 있으면 건너뛴다)
[root@db2 ~]# [ -e /etc/mongod.conf.before-137 ] || \cp -p /etc/mongod.conf /etc/mongod.conf.before-137
# security: 가 주석이면 주석을 푼다
[root@db2 ~]# grep -q '^security:' /etc/mongod.conf || sed -i 's/^#security:/security:/' /etc/mongod.conf
```

> DB2 는 5장 · 64쪽에서 이미 security: 가 있어서 건너뛴다

```bash
# 로그인 필요 설정이 없으면 추가한다
[root@db2 ~]# grep -q '^ *authorization:' /etc/mongod.conf || sed -i '/^security:/a\    author
ization: enabled' /etc/mongod.conf
```

> DB2 는 이미 있어서 건너뛴다

```bash
# keyFile 줄이 없으면 security: 아래에 추가한다
[root@db2 ~]# grep -q '^ *keyFile:' /etc/mongod.conf || sed -i '/^security:/a\   keyFile: /et
c/mongod.key' /etc/mongod.conf
# replication: 이 주석(#replication:)이면 주석을 푼다
[root@db2 ~]# grep -q '^replication:' /etc/mongod.conf || sed -i 's/^#replication:/replication:/' /etc/mongod.conf
# 세트 이름이 없으면 replication: 아래에 추가한다
[root@db2 ~]# grep -q '^ *replSetName:' /etc/mongod.conf || sed -i '/^replication:/a\   replS
etName: rs0' /etc/mongod.conf
# net(bindIp) · security · replication 블록을 확인한다
[root@db2 ~]# grep -nA3 -E '^(net|security|replication):' /etc/mongod.conf
# YAML 문법을 확인한다 (5장 · 64쪽과 같은 방법)
[root@db2 ~]# python3 -c 'import yaml; yaml.safe_load(open("/etc/mongod.conf"))' && echo "YAML OK"
```

> 「YAML OK」가 나와야 재시작한다

```bash
# mongod 를 재시작한다
[root@db2 ~]# systemctl restart mongod
```

> 이때부터 검색이 잠깐 멈춘다

```bash
# 상태를 확인한다
[root@db2 ~]# systemctl is-active mongod
[root@db2 ~]# ss -ltn | grep 27017
# 세트 멤버로 켜졌는지 확인한다
[root@db2 ~]# mongosh --quiet --host 127.0.0.1 --eval 'const h=db.hello(); print(h.isreplicaset, "|", h.info)'
```

> rs.initiate 전이라 「설정 없음」이 정상

13-7. 복제본 세트 묶기

- DB2 한 대로 rs0 을 시작한 뒤 rs2 · rs3 를 더합니다.

```bash
# mongosh 로 관리자 로그인한다
[root@db2 ~]# mongosh --host 127.0.0.1 -u root -p --authenticationDatabase admin
```

> 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# ① DB2 만으로 rs0 세트를 시작한다
test> rs.initiate({
   _id: "rs0",
   members: [
     { _id: 0, host: "dbserver2.cloud.com:27017", priority: 2 }
   ]
})
```

> priority 2 = 평소 PRIMARY 는 DB2

```bash
# 10초쯤 기다린 뒤 DB2 가 PRIMARY 인지 본다
test> db.hello().isWritablePrimary
```

> true 가 나오면 DB2 가 PRIMARY (검색이 다시 된다)

```bash
# ② rs2 를 추가한다
test> rs.add({ host: "dbserver2rs2.cloud.com:27017", priority: 1 })
# ③ rs3 를 추가한다
test> rs.add({ host: "dbserver2rs3.cloud.com:27017", priority: 1 })
# ④-1 멤버 상태를 본다: 이름 | 상태 | 정상(1) | 복사해 오는 곳
test> rs.status().members.forEach(m => print(m.name, "|", m.stateStr, "|", m.health, "|", m.syncSourceHost || "-"))
# ④-2 설정을 본다: 이름 | priority | 투표권
test> rs.conf().members.forEach(m => print(m.host, "|", m.priority, "|", m.votes))
# ④-3 SECONDARY 가 PRIMARY 보다 얼마나 늦는지 본다
test> rs.printSecondaryReplicationInfo()
```

> 0 secs 가 정상

13-8. 계정 접속 제한

- tour_writer · tour_backup 계정이 127.0.0.1 과 DB2 자기 IP(10.10.56.103)에서만 로그인되게 합니다.

```bash
# mongosh 로 관리자 로그인한다
[root@db2 ~]# mongosh --host 127.0.0.1 -u root -p --authenticationDatabase admin
```

> 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# ① tour_writer: 127.0.0.1 과 DB2 자기 IP 를 허용한다
test> db.getSiblingDB("tourdb").updateUser("tour_writer", {
   authenticationRestrictions: [ { clientSource: ["127.0.0.1", "10.10.56.103"] } ]
})
# ② tour_backup: 127.0.0.1 과 DB2 자기 IP 를 허용한다
test> db.getSiblingDB("admin").updateUser("tour_backup", {
   authenticationRestrictions: [ { clientSource: ["127.0.0.1", "10.10.56.103"] } ]
})
# ③ 확인한다: 계정 | 역할 | 접속 제한
test> [["tourdb","tour_writer"],["admin","tour_backup"],["tourdb","tour_reader"]].forEach
(([d,u]) => {
   const x = db.getSiblingDB(d).getUser(u, { showAuthenticationRestrictions: true });
   print(d + "." + u, "|", x.roles.map(r => r.role).join(","), "|", JSON.stringify(x.authenticationRestrictions))})
# mongosh 에서 나간다
test> exit
# tour_writer 로 세트 주소에 접속해 PRIMARY 이름 | places 건수를 본다
[root@db2 ~]# mongosh --quiet "mongodb://dbserver2.cloud.com:27017,dbserver2rs2.cloud.com:27017,dbserver2rs3.cloud.com:27017/tourdb?replicaSet=rs0&authSource=tourdb" -u tour_writer -p\--eval 'print(db.hello().primary, "|", db.places.countDocuments({}))'
```

> 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# tour_backup 으로 세트 주소에 접속해 로그인된 계정을 본다
[root@db2 ~]# mongosh --quiet "mongodb://dbserver2.cloud.com:27017,dbserver2rs2.cloud.com:27017,dbserver2rs3.cloud.com:27017/admin?replicaSet=rs0&authSource=admin" -u tour_backup -p \--eval 'print(JSON.stringify(db.runCommand({connectionStatus:1}).authInfo.authenticatedUsers))'
```

> 비밀번호는 직접 정한 비밀번호를 입력한다

13-9. DB2 스크립트 변경

- DB2 의 수집 · 백업 스크립트가 127.0.0.1 한 대 대신 세트 주소(세 서버 + replicaSet=rs0)로 접속하게 바꿉니다.
- 바꾸는 파일은 .env · rawdb.py · daily.sh · tour-backup.sh 네 개입니다.

```bash
# 작업 폴더로 이동한다
[root@db2 ~]# cd /opt/tour-collector
# 파이썬 파일 목록을 본다
[root@db2 tour-collector]# ls *.py
# 파이썬 · 쉘 스크립트에서 MongoDB 접속과 관련된 줄을 찾는다 (줄 번호 포함)
[root@db2 tour-collector]# grep -n -E "MongoClient|MONGO_|mongodb://|authSource|replicaSet|connect\(" *.py daily.sh
# .env 의 MongoDB 설정을 본다
[root@db2 tour-collector]# grep -E '^MONGO_' .env | grep -v PASSWORD
```

> 비밀번호 줄은 빼고 출력한다. API 키도 출력되지 않는다

```bash
# 백업 스크립트에서 접속과 관련된 줄을 찾는다
[root@db2 tour-collector]# grep -n -E "mongodump|mongosh|--host|127\.0\.0\.1" /usr/local/sbin/tour-backup.sh
# ── 파일 수정 ──
# 백업 폴더를 만들고 파일 4개를 백업한다 (이미 있으면 건너뛴다)
[root@db2 tour-collector]# mkdir -p /root/backup/1310 && chmod 700 /root/backup/1310
[root@db2 tour-collector]# [ -e /root/backup/1310/env ]            || \cp -p .env /root/back
up/1310/env
[root@db2 tour-collector]# [ -e /root/backup/1310/rawdb.py ]       || \cp -p rawdb.py /root/
backup/1310/rawdb.py
[root@db2 tour-collector]# [ -e /root/backup/1310/daily.sh ]       || \cp -p daily.sh /root/
backup/1310/daily.sh
[root@db2 tour-collector]# [ -e /root/backup/1310/tour-backup.sh ] || \cp -p /usr/local/sbin/tour-backup.sh /root/backup/1310/tour-backup.sh
[root@db2 tour-collector]# ls -l /root/backup/1310
# 바꿀 줄이 정확히 몇 개인지 먼저 확인한다
[root@db2 tour-collector]# grep -c 'host=ENV\["MONGO_HOST"\], port=' rawdb.py
[root@db2 tour-collector]# grep -cE '^ *authSource=ENV\["MONGO_AUTH_SOURCE"\],$' rawdb.py
[root@db2 tour-collector]# grep -c '@127.0.0.1:27017/tourdb?authSource=tourdb' daily.sh
[root@db2 tour-collector]# grep -c '@127.0.0.1:27017/tourdb?authSource=tourdb' /usr/local/sbin/tour-backup.sh
[root@db2 tour-collector]# grep -c -- '--host=127.0.0.1 ' /usr/local/sbin/tour-backup.sh
[root@db2 tour-collector]# grep -c '^MONGO_REPLICA_SET=' .env
```

> 순서대로 1, 1, 1, 1, 1, 0 이어야 진행한다

```bash
# .env: 접속 주소를 세 서버로 바꾸고 세트 이름 줄을 추가한다
[root@db2 tour-collector]# sed -i 's/^MONGO_HOST=.*/MONGO_HOST=dbserver2.cloud.com,dbserver2rs2.cloud.com,dbserver2rs3.cloud.com/' .env
[root@db2 tour-collector]# sed -i '$a MONGO_REPLICA_SET=rs0' .env
# .env 권한을 다시 맞춘다 (600, tourcollect)
[root@db2 tour-collector]# chown tourcollect:tourcollect .env && chmod 600 .env
# rawdb.py: 주소를 쉼표로 나눠 목록으로 넘기게 한다
[root@db2 tour-collector]# sed -i 's/host=ENV\["MONGO_HOST"\], port=/host=ENV["MONGO_HOST"].split(","), port=/' rawdb.py
# rawdb.py: authSource 줄 아래에 같은 들여쓰기로 replicaSet 을 추가한다
[root@db2 tour-collector]# sed -i -E 's/^( *)(authSource=ENV\["MONGO_AUTH_SOURCE"\],)$/\1\2\\1replicaSet=ENV.get("MONGO_REPLICA_SET") or None,/' rawdb.py
# daily.sh: 정제 · 검사 mongosh 접속 주소를 세트 주소로 바꾼다
[root@db2 tour-collector]# sed -i 's#@127\.0\.0\.1:27017/tourdb?authSource=tourdb#@dbserver2.cloud.com:27017,dbserver2rs2.cloud.com:27017,dbserver2rs3.cloud.com:27017/tourdb?authSource=tourdb\&replicaSet=rs0#' daily.sh
```

> & 는 \& 로 써야 그대로 들어간다

```bash
# tour-backup.sh: 기록 mongosh 접속 주소를 세트 주소로 바꾼다
[root@db2 tour-collector]# sed -i 's#@127\.0\.0\.1:27017/tourdb?authSource=tourdb#@dbserver2.cloud.com:27017,dbserver2rs2.cloud.com:27017,dbserver2rs3.cloud.com:27017/tourdb?authSource=tourdb\&replicaSet=rs0#' /usr/local/sbin/tour-backup.sh
# tour-backup.sh: mongodump 주소를 세트 주소로 바꾼다
[root@db2 tour-collector]# sed -i 's#--host=127\.0\.0\.1 #--host=rs0/dbserver2.cloud.com:27017,dbserver2rs2.cloud.com:27017,dbserver2rs3.cloud.com:27017 #' /usr/local/sbin/tour-backup.sh
```

> 형식: 세트이름/서버,서버,서버

```bash
# 소유자 · 권한을 다시 확인한다
[root@db2 tour-collector]# chown tourcollect:tourcollect rawdb.py daily.sh
[root@db2 tour-collector]# ls -l .env rawdb.py daily.sh /usr/local/sbin/tour-backup.sh
```

> daily.sh · rawdb.py 는 tourcollect, tour-backup.sh 는 root 700

```bash
# 바뀐 줄을 확인한다
[root@db2 tour-collector]# grep -E '^MONGO_' .env | grep -v PASSWORD
[root@db2 tour-collector]# sed -n '17,25p' rawdb.py
[root@db2 tour-collector]# grep -n 'replicaSet' daily.sh /usr/local/sbin/tour-backup.sh
[root@db2 tour-collector]# grep -n -- '--host=' /usr/local/sbin/tour-backup.sh
```

> 비밀번호 · API 키는 출력되지 않는다

```bash
# 문법을 검사한다 (파이썬 1개, 쉘 2개)
[root@db2 tour-collector]# venv/bin/python -m py_compile rawdb.py
[root@db2 tour-collector]# bash -n daily.sh
[root@db2 tour-collector]# bash -n /usr/local/sbin/tour-backup.sh
```

> 아무것도 안 나오면 정상

```bash
# 새 md5 를 기록해 둔다
[root@db2 tour-collector]# md5sum rawdb.py daily.sh /usr/local/sbin/tour-backup.sh
```

13-10. Fast API 연결

- Backend(FastAPI)도 세트 주소로 접속하게 바꿉니다.
- config/settings.py · db/mongodb.py · .env 를 고치고 서비스를 재시작합니다.

```bash
# 작업 폴더로 이동한다
[root@backend ~]# cd /opt/tour-backend
# MongoDB 접속 코드(MongoClient 만드는 부분과 설정 이름)를 찾는다
[root@backend tour-backend]# grep -n -E "MongoClient|mongo_|replica|directConnection|serverSelection" db/mongodb.py config/settings.py
# .env 의 MongoDB 설정을 본다 (비밀번호 줄은 빼고)
[root@backend tour-backend]# grep -E '^MONGO_' .env | grep -v PASSWORD
# Backend 에서 세 서버의 27017 에 닿는지 본다 (13-4 방화벽 확인)
[root@backend tour-backend]# for h in dbserver2 dbserver2rs2 dbserver2rs3; do timeout 3 bash-c "echo > /dev/tcp/$h.cloud.com/27017" && echo "$h 27017 OK" || echo "$h 27017 실패"; done
# settings.py: mongo_auth_source 줄 아래에 세트 이름 항목을 추가한다 (없으면 None)
[root@backend tour-backend]# sed -i -E 's/^( *)(mongo_auth_source: str = "tourdb".*)$/\1\2\\1mongo_replica_set: str | None = None                    # 복제본 세트 이름 (13-11, 없으면 한
대 접속)/' config/settings.py
# mongodb.py: 주소를 쉼표로 나눠 목록으로 넘기게 한다
[root@backend tour-backend]# sed -i -E 's/^( *)host=s\.mongo_host,$/\1host=s.mongo_host.split(","),/' db/mongodb.py
# mongodb.py: authSource 줄 아래에 같은 들여쓰기로 replicaSet 을 추가한다
[root@backend tour-backend]# sed -i -E 's/^( *)(authSource=s\.mongo_auth_source,.*)$/\1\2\
\1replicaSet=s.mongo_replica_set or None,     # 복제본 세트 rs0 (13-11)/' db/mongodb.py
# 문법을 검사한다 — .env 를 바꾸기 전에 확인
[root@backend tour-backend]# venv/bin/python -m py_compile config/settings.py db/mongodb.py
```

> 아무것도 안 나오면 정상

```bash
# .env: 접속 주소를 세 서버로 바꾸고 세트 이름 줄을 추가한다
[root@backend tour-backend]# sed -i 's/^MONGO_HOST=.*/MONGO_HOST=dbserver2.cloud.com,dbserver2rs2.cloud.com,dbserver2rs3.cloud.com/' .env
[root@backend tour-backend]# sed -i '$a MONGO_REPLICA_SET=rs0' .env
# 소유자 · 권한을 맞춘다 (.env 는 600)
[root@backend tour-backend]# chown -R tourapp:tourapp /opt/tour-backend
[root@backend tour-backend]# chmod 600 .env
# 바뀐 줄을 확인한다 (비밀번호 줄 제외)
[root@backend tour-backend]# sed -n '29,37p' config/settings.py
[root@backend tour-backend]# sed -n '20,32p' db/mongodb.py
[root@backend tour-backend]# grep -E '^MONGO_' .env | grep -v PASSWORD
[root@backend tour-backend]# ls -l .env
# 재시작하고 상태를 확인한다
[root@backend tour-backend]# systemctl restart tour-backend
[root@backend tour-backend]# sleep 2; systemctl is-active tour-backend && curl -s http://127.0.0.1:8000/health; echo
# Backend 가 실제로 세트에 붙었는지 본다: PRIMARY | 세트 이름 | 알고 있는 멤버 | places 건수
[root@backend tour-backend]# sudo -u tourapp venv/bin/python -c "from db.mongodb import get_client, get_db; n=get_db().places.estimated_document_count(); c=get_client(); print(c.primary, '|', c.options.replica_set_name, '|', sorted(h for h,p in c.nodes), '|', n)"
# 검색 API 로 서울 전체 건수와 응답 시간을 본다
[root@backend tour-backend]# curl -s -o /tmp/s.json -w '%{http_code} %{time_total}s\n' 'http://127.0.0.1:8000/api/search?sido_code=11&size=1'
[root@backend tour-backend]# python3 -c 'import json; print("total", json.load(open("/tmp/s.json"))["total"])'
# 새 md5 를 기록해 둔다
[root@backend tour-backend]# md5sum config/settings.py db/mongodb.py
```

13-11. DB2 장애 전환 시험

- DB2 의 mongod 를 일부러 멈춰 다른 멤버가 PRIMARY 를 넘겨받는지, 그동안 검색이 얼마나 끊기는지 봅니다.
- Backend → DB2 → rs2 → DB2 → Backend 순서로 옮겨 다닙니다.

```bash
# ── A. Backend: DB1 상태 확인 + 검색 기록 시작 ──
# 서버를 확인한다
[root@backendserver ~]# hostname
```

> 프롬프트가 [root@backendserver ...] 인지 확인

```bash
# DB1 MariaDB 가 켜진 지 몇 초인지 본다
[root@backendserver ~]# mariadb -h 10.10.56.102 -u tour_reader -p -e "SHOW GLOBAL STATUS LIKE 'Uptime';"
```

> 수백 초 이상이면 안정. 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# 이전 기록 작업을 멈추고 파일을 지운다
[root@backendserver ~]# kill %1 2>/dev/null; rm -f /tmp/failover_1312.log
# 240초 동안 1초마다 기록한다: 시각 | 검색 응답코드 걸린시간 | health 결과
[root@backendserver ~]# ( end=$((SECONDS+240)); while [ $SECONDS -lt $end ]; do
    r=$(curl -s -o /dev/null -w '%{http_code} %{time_total}' --max-time 6 'http://127.0.0.1:8000/api/search?sido_code=11&size=1')h=$(curl -s --max-time 6 http://127.0.0.1:8000/health)echo "$(date +%T) $r $h"; sleep 1done ) > /tmp/failover_1312.log 2>&1 &
```

> health 는 mariadb · mongodb 를 따로 보여 준다

```bash
# 기록이 쌓이는지 확인한다
[root@backendserver ~]# sleep 4; cat /tmp/failover_1312.log
```

> 200 + {"status":"ok","mariadb":true,"mongodb":true} 이어야 시작한다

```bash
# DB2 로 이동한다
[root@backendserver ~]# ssh root@10.10.56.103
```

> root 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# ── B. DB2: mongod 멈춤 (장애 발생) ──
# 서버를 확인한다
[root@dbserver2 ~]# hostname
```

> 프롬프트가 [root@dbserver2 ~] 인지 확인

```bash
# 장애 발생 시각을 찍고 mongod 를 멈춘 뒤 확인한다
[root@dbserver2 ~]# date +%T; systemctl stop mongod; systemctl is-active mongod
```

> inactive 이면 멈춘 것이다. 시각은 E 에서 쓴다

```bash
# rs2 로 이동한다
[root@dbserver2 ~]# ssh root@10.10.56.104
```

> root 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# ── C. rs2: 새 PRIMARY 확인 + 쓰기 (DB2 가 꺼진 상태에서) ──
# 서버를 확인한다
[root@dbserver2rs2 ~]# hostname
```

> 프롬프트가 [root@dbserver2rs2 ~] 인지 확인

```bash
# 멤버 상태를 보고 새 PRIMARY 에 시험 문서를 쓴다
[root@dbserver2rs2 ~]# mongosh --quiet "mongodb://dbserver2rs2.cloud.com:27017,dbserver2rs3.cloud.com:27017/?replicaSet=rs0&authSource=admin" --eval 'rs.status().members.forEach(m => print(m.name, "|", m.stateStr, "|", m.health));print("새 PRIMARY:", db.hello().primary);const r = db.getSiblingDB("tourdb").failover_test.insertOne({ test: "13-12", at: new Date(),primary: db.hello().primary }, { writeConcern: { w: "majority" } });print("쓰기:", r.acknowledged);' -u root -p
```

> -p 는 맨 끝에 둔다. 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# 선거 흔적(이 서버가 PRIMARY 가 된 시각과 물러난 시각)을 로그에서 찾는다
[root@dbserver2rs2 ~]# grep -E '"Election succeeded|Transition to primary complete|Steppingdown|transition to SECONDARY' /var/log/mongodb/mongod.log | grep '2026-11-11T21:' | cut -c1-160
```

> 2026-11-11T21: 은 시험한 날짜 · 시(時)다. 다시 할 때는 그날 값으로 바꾼다

```bash
# rs2 에서 나가 DB2 로 돌아간다
[root@dbserver2rs2 ~]# exit
# ── D. DB2: mongod 다시 켬 → 확인 → 정리 ──
# 서버를 확인한다
[root@dbserver2 ~]# hostname
```

> 프롬프트가 [root@dbserver2 ~] 인지 확인

```bash
# 복구 시각을 찍고 mongod 를 켠 뒤 30초 기다린다
[root@dbserver2 ~]# date +%T; systemctl start mongod; sleep 30
```

> 30초 = 빠진 데이터 따라잡기 + PRIMARY 되찾기

```bash
# 멤버 상태, 꺼져 있을 때 쓴 문서가 DB2 에도 들어왔는지 보고 시험 컬렉션을 지운다
[root@dbserver2 ~]# mongosh --quiet --host 127.0.0.1 --authenticationDatabase admin --eval 'rs.status().members.forEach(m => print(m.name, "|", m.stateStr, "|", m.health));print("PRIMARY:", db.hello().primary);db.getSiblingDB("tourdb").failover_test.find({}, {_id:0}).forEach(d => print("시험 문서:", JSON.stringify(d)));print("삭제:", db.getSiblingDB("tourdb").failover_test.drop());' -u root -p
```

> -p 는 맨 끝에 둔다. 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# DB2 에서 나가 Backend 로 돌아간다
[root@dbserver2 ~]# exit
# ── E. Backend: 기록 분석 (A 시작 후 4분 뒤) ──
# 서버를 확인한다
[root@backendserver ~]# hostname
```

> 프롬프트가 [root@backendserver ...] 인지 확인

```bash
# 기록이 끝났는지 본다
[root@backendserver ~]# jobs
```

> Done 이어야 한다

```bash
# 검색 응답코드별 횟수를 센다
[root@backendserver ~]# awk '{print $2}' /tmp/failover_1312.log | sort | uniq -c
# health 에서 mongodb / mariadb 가 false 였던 줄 수를 센다
[root@backendserver ~]# grep -c '"mongodb":false' /tmp/failover_1312.log
[root@backendserver ~]# grep -c '"mariadb":false' /tmp/failover_1312.log
# 200 이 아니거나 health 가 ok 가 아닌 줄을 전부 본다
[root@backendserver ~]# grep -v ' 200 .*"status":"ok"' /tmp/failover_1312.log
# 장애 구간 앞뒤 기록을 본다
[root@backendserver ~]# awk '$1>="21:25:25" && $1<="21:26:30" {print $1, $2, $3}' /tmp/failover_1312.log
```

> 시각은 B · D 에서 찍은 값으로 바꾼다

13-12. Secondary 백업

- 백업(mongodump)이 PRIMARY 대신 SECONDARY 에서 데이터를 읽게 tour-backup.sh 를 고칩니다.
- 스크립트는 그대로 DB2 에서 돌고, 읽는 곳만 SECONDARY 로 바뀝니다.
- 전부 DB2 에서 합니다.

```bash
# ── ① 시작 전 상태 확인 ──
# 서버를 확인한다
[root@dbserver2 ~]# hostname
```

> 프롬프트가 [root@dbserver2 ~] 인지 확인

```bash
# 멤버 상태와 장애 전환 시험 컬렉션이 남아 있지 않은지 본다
[root@dbserver2 ~]# mongosh --quiet --host 127.0.0.1 --authenticationDatabase admin --eval 'rs.status().members.forEach(m => print(m.name, "|", m.stateStr, "|", m.health));print("failover_test 남음:", db.getSiblingDB("tourdb").getCollectionNames().includes("failover_test"));' -u root -p
```

> -p 는 맨 끝에 둔다. 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# 수집 · 백업이 지금 돌고 있지 않은지 본다
[root@dbserver2 ~]# systemctl show -p ActiveState --value tour-collect.service tour-backup.service
```

> 둘 다 inactive 이면 진행

```bash
# ── ② tour-backup.sh 수정: SECONDARY 에서 읽기 ──
# 스크립트를 백업한다 (이미 있으면 건너뛴다)
[root@dbserver2 ~]# mkdir -p /root/backup/1313 && chmod 700 /root/backup/1313
[root@dbserver2 ~]# [ -e /root/backup/1313/tour-backup.sh ] || \cp -p /usr/local/sbin/tour-backup.sh /root/backup/1313/tour-backup.sh
# 바꿀 줄을 확인한다
[root@dbserver2 ~]# grep -c -- '--host=rs0/' /usr/local/sbin/tour-backup.sh
[root@dbserver2 ~]# grep -c -- '--readPreference' /usr/local/sbin/tour-backup.sh
```

> 1, 0 이어야 진행한다

```bash
# mongodump --host 바로 뒤에 --readPreference=secondaryPreferred 를 추가한다
[root@dbserver2 ~]# sed -i 's#\(--host=rs0/[^ ]*\) #\1 --readPreference=secondaryPreferred
#' /usr/local/sbin/tour-backup.sh
# 들어갔는지 확인한다
[root@dbserver2 ~]# grep -n -- '--readPreference' /usr/local/sbin/tour-backup.sh
```

> 40줄에 --readPreference=secondaryPreferred 가 보이면 성공

```bash
# 문법 검사 + 권한 + 새 md5 를 확인한다
[root@dbserver2 ~]# bash -n /usr/local/sbin/tour-backup.sh
[root@dbserver2 ~]# ls -l /usr/local/sbin/tour-backup.sh
[root@dbserver2 ~]# md5sum /usr/local/sbin/tour-backup.sh
```

> 문법 검사는 출력이 없으면 정상. 권한은 700 root

```bash
# ── ③ 백업 실행 + SECONDARY 에서 읽었는지 증거 ──
# 세 서버의 「읽은 문서 수」를 보는 명령을 파일로 저장한다 (cat 부터 EOF 까지 통째로)
[root@dbserver2 ~]# cat > /root/read_count_1313.js <<'EOF'
const pw = encodeURIComponent(passwordPrompt());
["dbserver2", "dbserver2rs2", "dbserver2rs3"].forEach(h => {
  const c = new Mongo(`mongodb://root:${pw}@${h}.cloud.com:27017/?directConnection=true&authSource=admin`);const a = c.getDB("admin");print(h, "|", a.hello().isWritablePrimary ? "PRIMARY " : "SECONDARY", "| 읽은 문서 수", a.serverStatus().metrics.document.returned);});
EOF
```

> 비밀번호는 파일에 적지 않는다. 실행할 때 한 번만 물어본다

```bash
# 백업 전 읽은 문서 수를 본다
[root@dbserver2 ~]# mongosh --quiet --nodb /root/read_count_1313.js
```

> root 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# 백업을 1회 실행한다 (타이머와 똑같이 서비스로, 끝날 때까지 기다린다)
[root@dbserver2 ~]# systemctl start tour-backup.service
[root@dbserver2 ~]# systemctl show -p Result --value tour-backup.service
# 백업 후 읽은 문서 수를 본다
[root@dbserver2 ~]# mongosh --quiet --nodb /root/read_count_1313.js
```

> 백업 전과 비교해 SECONDARY 쪽 숫자가 늘었는지 본다

```bash
# 방금 만든 백업 파일을 본다
[root@dbserver2 ~]# ls -lt /var/backups/mongodb/daily | head -5
# 방금 백업 기록을 본다
[root@dbserver2 ~]# mongosh --quiet "mongodb://dbserver2.cloud.com:27017,dbserver2rs2.cloud.com:27017,dbserver2rs3.cloud.com:27017/tourdb?replicaSet=rs0&authSource=tourdb" --eval 'db.collect_logs.find({job:"backup"}).sort({started_at:-1}).limit(1).forEach(d => print(d.started_at.toLocaleString("ko-KR",{timeZone:"Asia/Seoul"}), "|", d.status, "|", d.result.file, "| remote", d.result.remote))' -u tour_writer -p
```

> -p 는 맨 끝에 둔다. tour_writer 비밀번호는 직접 정한 비밀번호를 입력한다

```bash
# 확인용 파일을 지운다
[root@dbserver2 ~]# rm -f /root/read_count_1313.js
```

