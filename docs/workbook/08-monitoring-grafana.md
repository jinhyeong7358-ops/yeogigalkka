# Monitoring · Grafana

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

- 기준: Rocky Linux 10.2.

## 0. 이 파트로 만드는 것

- Monitoring 서버(10.10.56.107)에 Grafana · Prometheus · Loki · Tempo 를 두고, frontend ·backend · db1 · db2 의 Alloy 가 메트릭은 Prometheus 로, 로그는 Loki 로 보냅니다.
- 사용자는 Frontend 10.10.0.231:3000 으로 접속하고 Nginx 가 Grafana 로 넘깁니다.
[수집]  frontend · backend · db1 · db2 의 Alloy

├─ 메트릭 ── remote_write ──▶ 10.10.56.107:9090 Prometheus

```text
        └─ 로그     ── push ──────────▶ 10.10.56.107:3100 Loki
[조회] Grafana 10.10.56.107:3000 ──▶ Prometheus · Loki
[접속] 브라우저 ──▶ 10.10.0.231:3000 Nginx ──▶ 10.10.56.107:3000 Grafana
```

> 로그인 없이 보기(익명 Viewer)가 켜져 있어 발표 때 바로 열 수 있다 (2-9)

```text
서버         IP                       구성 요소                    포트                역할
fronten    10.10.0.231 / 10.10.   Nginx, Alloy             3000              리버스 프록시, 메트릭 · 로
d          56.100                                                              그 전송
backend    10.10.56.101           Alloy                    —                 메트릭 · 로그 전송
db1        10.10.56.102           Alloy                    —                 메트릭 · 로그 전송
db2        10.10.56.103           Alloy                    —                 메트릭 · 로그 전송
monitor    10.10.56.107           Grafana, Prometheus, L   3000, 9090, 310   시각화, 메트릭 · 로그 · 트
ing                                 oki, Tempo               0, 4317           레이스 저장
db1-bac    10.10.56.106           Alloy 중지                 —                 대시보드 대상 제외
kup
```

- 설정 문서와 실제 서버

```text
항목          설정 문서                    실제 서버
판           Grafana 저장소 최신 ·         Grafana 13.3.0 · Prometheus 3.16.0 · Loki 3.7.9 · Tempo 3.1.1 · A
            Prometheus 최신            lloy 1.21.3
Alloy 꺼     monitoring · db1-back    .106 inactive, .104 · .105 · .107 은 Alloy 없음 (네 대). rs2 · rs3
진 서버        up 두 대                   은 감시 대상 표에 없음
Tempo 포     4317 (OTLP)              3200 이 열려 있음. 4317 은 그때 목록에 없었음
트
root_url    http://10.10.0.231:    .107 파일은 http://localhost:3000/ 그대로. 고장은 아님 — 브라우저 실
(2-8)       3000/                    시간 연결 정상
그 밖         —                        .231 에 안 쓰는 옛 Grafana 10.2.6 (꺼짐 · disabled). .107 의 8000
                                     번 Python 은 지금 안 떠 있음. .107 mongod 는 failed
```

2-1. 디스크 마운트 확인

```bash
# 마운트 상태 확인
[root@monitoringserver ~]# df -h
# 장치별 파일시스템과 UUID 확인
[root@monitoringserver ~]# lsblk -f
# 부팅 때 자동 마운트 설정 확인
[root@monitoringserver ~]# cat /etc/fstab
  > UUID=… /        ext4 defaults 1 1
  > UUID=… /BACKUP ext4 defaults 1 2
  > UUID=… /DATA    xfs   defaults 0 0
  > UUID=… none     swap defaults 0 0
```

> UUID 값은 서버마다 다르다

```bash
# fstab 검증
[root@monitoringserver ~]# findmnt --verify
```

> Success 가 나오면 정상

```text
장치                    마운트 위치                 파일시스템                 크기         용도
/dev/sda2             /                      ext4                  59G        OS
/dev/sda3             /DATA                  xfs                   20G        데이터
/dev/sda4             /BACKUP                ext4                  9.8G       백업
```

2-2. Grafana · Alloy · Loki · Tempo 설치

```bash
# grafana 공식 저장소 등록
[root@monitoringserver ~]# vi /etc/yum.repos.d/grafana.repo
  > [grafana]
  > name=grafana
  > baseurl=https://rpm.grafana.com
  > repo_gpgcheck=1
  > enabled=1
  > gpgcheck=1
  > gpgkey=https://rpm.grafana.com/gpg.key
  > sslverify=1
# grafana 저장소에서만 4개 패키지 설치
[root@monitoringserver ~]# dnf install -y --disablerepo="*" --enablerepo="grafana" grafana alloy loki tempo
```

> --disablerepo="*" : 다른 저장소의 같은 이름 패키지가 섞이지 않게 한다

```bash
# 설치 확인
[root@monitoringserver ~]# rpm -q grafana alloy loki tempo
# Grafana 등록 및 시작
[root@monitoringserver ~]# systemctl daemon-reload
[root@monitoringserver ~]# systemctl enable --now grafana-server
[root@monitoringserver ~]# sleep 15
# 상태 확인
[root@monitoringserver ~]# systemctl is-active grafana-server
[root@monitoringserver ~]# ss -tlnp | grep ':3000 '
[root@monitoringserver ~]# curl -s localhost:3000/api/health
```

> "database": "ok" 가 나오면 정상

2-3. Grafana 재설치

- 순서만 옮깁니다.

```bash
# 기존 Grafana 완전 삭제
[root@monitoringserver ~]# systemctl stop grafana-server
[root@monitoringserver ~]# systemctl disable grafana-server
[root@monitoringserver ~]# dnf remove -y "grafana*"
[root@monitoringserver ~]# rm -rf /usr/share/grafana /var/lib/grafana /etc/grafana /var/log/grafana /run/grafana
[root@monitoringserver ~]# rm -f /etc/tmpfiles.d/grafana.conf
[root@monitoringserver ~]# dnf clean all
# 남은 패키지 확인
[root@monitoringserver ~]# rpm -qa | grep -i grafana
```

> 아무것도 안 나오면 정상

```bash
# grafana 저장소에서만 재설치
[root@monitoringserver ~]# dnf install -y --disablerepo="*" --enablerepo="grafana" grafana
# 판과 제공사 확인
[root@monitoringserver ~]# rpm -qi grafana | grep -E "Version|Vendor"
# 디렉터리 권한 확인
[root@monitoringserver ~]# ls -ld /etc/grafana /etc/grafana/provisioning /var/lib/grafana /var/log/grafana /run/grafana
# 등록 및 시작
[root@monitoringserver ~]# systemctl daemon-reload
[root@monitoringserver ~]# systemctl enable --now grafana-server
[root@monitoringserver ~]# sleep 15
# 상태 확인
[root@monitoringserver ~]# systemctl is-active grafana-server
[root@monitoringserver ~]# curl -s localhost:3000/api/health
```

2-4. Prometheus 설치

```bash
# 최신 판 번호 조회
[root@monitoringserver ~]# VER=$(curl -sIL -o /dev/null -w '%{url_effective}' https://github.com/prometheus/prometheus/releases/latest | sed 's#.*/tag/v##')
[root@monitoringserver ~]# echo $VER
```

> 11-13 서버에 깔린 판은 3.16.0

```bash
# 다운로드 및 압축 해제
[root@monitoringserver ~]# curl -L -o /tmp/prometheus-${VER}.linux-amd64.tar.gz https://github.com/prometheus/prometheus/releases/download/v${VER}/prometheus-${VER}.linux-amd64.tar.gz
[root@monitoringserver ~]# tar xzf /tmp/prometheus-${VER}.linux-amd64.tar.gz -C /tmp
# 실행 계정 생성
[root@monitoringserver ~]# useradd --no-create-home --shell /bin/false prometheus
# 설정 · 데이터 디렉터리 생성
[root@monitoringserver ~]# mkdir -p /etc/prometheus /var/lib/prometheus
# 실행 파일과 설정 파일 복사
[root@monitoringserver ~]# cp /tmp/prometheus-${VER}.linux-amd64/prometheus /tmp/prometheus-${VER}.linux-amd64/promtool /usr/local/bin/
[root@monitoringserver ~]# cp /tmp/prometheus-${VER}.linux-amd64/prometheus.yml /etc/prometheus/
# 소유자 변경
[root@monitoringserver ~]# chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
[root@monitoringserver ~]# chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool
# SELinux 라벨 복구
[root@monitoringserver ~]# restorecon -Rv /usr/local/bin/prometheus /usr/local/bin/promtool
# 서비스 파일 작성
[root@monitoringserver ~]# cat > /etc/systemd/system/prometheus.service <<'EOF'
[Unit]
Description=Prometheus Time Series Database
Wants=network-online.target
After=network-online.target
[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file=/etc/prometheus/prometheus.yml \
    --storage.tsdb.path=/var/lib/prometheus/ \
    --web.listen-address=0.0.0.0:9090 \
    --web.enable-remote-write-receiver
Restart=always
[Install]
WantedBy=multi-user.target
EOF
# 등록 및 시작
[root@monitoringserver ~]# systemctl daemon-reload
[root@monitoringserver ~]# systemctl enable --now prometheus
# 상태 확인
[root@monitoringserver ~]# systemctl is-active prometheus
[root@monitoringserver ~]# ss -tlnp | grep ':9090 '
[root@monitoringserver ~]# curl -s localhost:9090/-/ready
```

> Prometheus Server is Ready. 가 나오면 정상

```bash
# /etc/prometheus/prometheus.yml 주요 내용
  > global:
  >   scrape_interval: 15s
  >   evaluation_interval: 15s
  > scrape_configs:
  >   - job_name: "prometheus"
  >     static_configs:
  >       - targets: ["localhost:9090"]
  >         labels:
  >           app: "prometheus"
  >     scrape_native_histograms: true
실행 옵션                                역할
--config.file                        설정 파일 위치
--storage.tsdb.path                  메트릭 저장 위치
--web.listen-address=0.0.0.0:9090    모든 인터페이스에서 9090 수신
--web.enable-remote-write-receiver   Alloy 가 보내는 메트릭 수신 (이게 없으면 remote_write 가 거절됨)
```

2-5. Loki 설정

```bash
# 패키지 확인
[root@monitoringserver ~]# rpm -q loki
# 설정 · 데이터 디렉터리 생성
[root@monitoringserver ~]# mkdir -p /etc/loki /var/lib/loki
# 설정 파일 작성
[root@monitoringserver ~]# vi /etc/loki/config.yml
  > auth_enabled: false
  > server:
  >   http_listen_port: 3100
  >   grpc_listen_port: 9096
  > common:
  >   instance_addr: 127.0.0.1
  >   path_prefix: /var/lib/loki
  >   storage:
  >     filesystem:
  >       chunks_directory: /var/lib/loki/chunks
  >       rules_directory: /var/lib/loki/rules
  >   replication_factor: 1
  >   ring:
  >     kvstore:
  >       store: inmemory
  > schema_config:
  >   configs:
  >     - from: 2024-01-01
  >       store: tsdb
  >       object_store: filesystem
  >       schema: v13
  >       index:
  >         prefix: index_
  >         period: 24h
# 소유자 변경
[root@monitoringserver ~]# chown -R loki:loki /var/lib/loki /etc/loki
# 등록 및 시작
[root@monitoringserver ~]# systemctl enable --now loki
# 상태 확인
[root@monitoringserver ~]# systemctl is-active loki
[root@monitoringserver ~]# ss -tlnp | grep -E ':3100 |:9096 '
[root@monitoringserver ~]# curl -s localhost:3100/ready
[root@monitoringserver ~]# ls -l /var/lib/loki
```

> ready 가 나오면 정상

```text
항목                               값                       역할
auth_enabled                     false                   인증 없이 로그 수신
http_listen_port                 3100                    로그 수신 · 조회 포트
path_prefix                      /var/lib/loki           로그 저장 위치
replication_factor               1                       단일 서버 구성
period                           24h                     하루 단위 인덱스
```

2-6. Alloy 설정

- 각 서버의 Alloy 가 메트릭은 Prometheus 로, 로그는 Loki 로 보내며 hostname 라벨로 서버를 구분합니다.
- 아래는 모니터링 서버 설정이고, 수집 서버는 전송 주소가 10.10.56.107, hostname 이 각 서버 이름으로 바뀝니다.

```bash
# /etc/alloy/config.alloy 내용 (모니터링 서버 판)
  > prometheus.exporter.unix "self" {
  >   enable_collectors = ["systemd"]
  >   systemd {
  >     unit_include = "(nginx|mariadb|mongod|sshd|firewalld|chronyd|alloy)[.]service"
  >   }
  > }
  > prometheus.scrape "linux_metrics" {
  >   targets         = prometheus.exporter.unix.self.targets
  >   forward_to      = [prometheus.remote_write.prom_remote.receiver]
  >   scrape_interval = "15s"
  > }
  > prometheus.remote_write "prom_remote" {
  >   endpoint { url = "http://127.0.0.1:9090/api/v1/write" }
  >   external_labels = { hostname = "monitoring" }
  > }
  > local.file_match "sys_logs" {
  >   path_targets = [
  >     {"__path__" = "/var/log/messages", "job" = "syslog", "hostname" = "monitoring"},
  >     {"__path__" = "/var/log/secure", "job" = "security", "hostname" = "monitoring"},
  >     {"__path__" = "/var/log/mongodb/mongod.log", "job" = "database", "hostname" = "monit
  oring"},
  >   ]
  > }
  > loki.source.file "log_scrape" {
  >   targets    = local.file_match.sys_logs.targets
  >   forward_to = [loki.write.loki_remote.receiver]
  > }
  > loki.write "loki_remote" {
  >   endpoint { url = "http://127.0.0.1:3100/loki/api/v1/push" }
  > }
```

> 수집 서버 판은 127.0.0.1 자리가 10.10.56.107, hostname 이 frontend · backend · db1 · db2로 바뀐다

```bash
# 설정 적용 (수집 서버 4대 같음)
[root@frontend ~]# systemctl restart alloy
[root@frontend ~]# systemctl is-active alloy
# 전송 오류 확인
[root@frontend ~]# journalctl -u alloy -n 30 --no-pager | grep -i error
# 모니터링 서버 자신의 Alloy 중지
[root@monitoringserver ~]# systemctl disable --now alloy; systemctl is-active alloy
```

> inactive 확인

```bash
# db1-backup 의 Alloy 중지
[root@monitoringserver ~]# ssh root@10.10.56.106 'systemctl disable --now alloy; systemctlis-active alloy'
```

> inactive 확인

```text
블록                                   역할
prometheus.exporter.unix             CPU · 메모리 · 디스크와 서비스 상태 수집
prometheus.scrape                    15초마다 수집
prometheus.remote_write              Prometheus 로 전송, hostname 라벨 부착
local.file_match                     수집할 로그 파일 지정
loki.source.file                     로그 파일 읽기
loki.write                           Loki 로 전송
```

2-7. 모니터링 서버 방화벽 설정

```bash
# 활성 존 확인
[root@monitoringserver ~]# firewall-cmd --get-active-zones
# 내부망 인터페이스의 존 이름 저장
[root@monitoringserver ~]# ZONE=$(firewall-cmd --get-zone-of-interface=enp0s8)
# 모니터링 포트 4개 열기
[root@monitoringserver ~]# for p in 9090 3100 4317 3000; do firewall-cmd --permanent --zone=$ZONE --add-port=$p/tcp; done
[root@monitoringserver ~]# firewall-cmd --reload
# 열린 포트 확인
[root@monitoringserver ~]# firewall-cmd --zone=$ZONE --list-ports
  > 9090/tcp 3100/tcp 4317/tcp 3000/tcp
[root@monitoringserver ~]# firewall-cmd --list-all
# 3000 을 프론트에서만 받도록 좁힐 때
[root@monitoringserver ~]# firewall-cmd --permanent --zone=$ZONE --remove-port=3000/tcp
[root@monitoringserver ~]# firewall-cmd --permanent --zone=$ZONE --add-rich-rule='rule family="ipv4" source address="10.10.56.100" port port="3000" protocol="tcp" accept'
[root@monitoringserver ~]# firewall-cmd --reload
[root@monitoringserver ~]# firewall-cmd --list-rich-rules
포트            서비스                          들어오는 쪽
3000          Grafana                      프론트 Nginx
9090          Prometheus                   수집 서버 Alloy 메트릭
3100          Loki                         수집 서버 Alloy 로그
4317          Tempo                        트레이스 OTLP
```

2-8. Grafana 주소 설정

```bash
# 설정 파일 수정 (앞의 ; 주석을 지워야 적용됨)
[root@monitoringserver ~]# vi /etc/grafana/grafana.ini
  > [server]
  > protocol = http
  > http_addr = 0.0.0.0
  > http_port = 3000
  > domain = 10.10.0.231
  > root_url = http://10.10.0.231:3000/
  > serve_from_sub_path = false
# 적용 확인
[root@monitoringserver ~]# grep -n "root_url\|^domain\|serve_from_sub_path" /etc/grafana/grafana.ini
# 재시작
[root@monitoringserver ~]# systemctl restart grafana-server
항목                         값                                  역할
http_addr                  0.0.0.0                            모든 인터페이스에서 수신
domain                     10.10.0.231                      외부 접속 주소
root_url                   http://10.10.0.231:3000/         링크 · 리다이렉트 기준 주소
serve_from_sub_path        false                              루트 경로로 서비스
```

> 기록과 서버가 다르다 : .107 의 실제 파일은 root_url = http://localhost:3000/ 그대로다

> 그래도 고장은 아니다. 브라우저로 http://10.10.0.231:3000 에 들어가면 대시보드 실시간 갱신(Live)이 된다

2-9. Grafana 데이터소스 · 익명 조회 · 대시보드

- Grafana 화면의 Connections → Data sources 에서 Prometheus 는 http://localhost:9090, Loki 는http://localhost:3100 으로 등록하고 Save & test 를 확인합니다.

```bash
# 관리자 비밀번호를 변수로 입력 (화면에 안 보임)
[root@monitoringserver ~]# read -s -p "Grafana admin 비밀번호: " PW; export PW; echo
```

> 직접 정한 비밀번호를 입력한다

```bash
# 로그인 확인
[root@monitoringserver ~]# curl -s -u "admin:$PW" localhost:3000/api/user
# 데이터소스 확인
[root@monitoringserver ~]# curl -s -u "admin:$PW" localhost:3000/api/datasources
```

> prometheus · loki 두 개가 나오면 정상

```bash
# 관리자 비밀번호 재설정 (잊었을 때만)
[root@monitoringserver ~]# runuser -u grafana -- grafana cli --homepath /usr/share/grafana --config /etc/grafana/grafana.ini admin reset-admin-password '<GRAFANA_ADMIN_PASSWORD>'
```

> <GRAFANA_ADMIN_PASSWORD> 자리에 새로 정한 비밀번호

```bash
# 익명 조회 허용
[root@monitoringserver ~]# cat >> /etc/grafana/grafana.ini <<'EOF'
[auth.anonymous]
enabled = true
org_name = Main Org.
org_role = Viewer
EOF
# 재시작 후 확인
[root@monitoringserver ~]# systemctl restart grafana-server
[root@monitoringserver ~]# sleep 5
[root@monitoringserver ~]# curl -s localhost:3000/api/health
# 대시보드 서버 목록을 4대로 제한 (python3 부터 EOF 까지 통째로)
[root@monitoringserver ~]# python3 - <<'EOF'
import json, base64, urllib.request, urllib.error, os
auth = "Basic " + base64.b64encode(("admin:" + os.environ["PW"]).encode()).decode()
H = 'hostname=~"frontend|backend|db1|db2"'
def get(uid):
    r = urllib.request.Request(f"http://localhost:3000/api/dashboards/uid/{uid}", headers=
{"Authorization": auth})
    return json.load(urllib.request.urlopen(r))["dashboard"]
def put(d):
     b = json.dumps({"dashboard": d, "overwrite": True, "message": "only 4 hosts"}).encode()r = urllib.request.Request("http://localhost:3000/api/dashboards/db", data=b, method="POST",headers={"Authorization": auth, "Content-Type": "application/json"})print(urllib.request.urlopen(r).read().decode())d = get("rYdddlPWk")q = 'label_values(node_uname_info{job="$job", %s}, nodename)' % Hfor v in d["templating"]["list"]:if v["name"] == "nodename":v["query"]["query"] = q; v["definition"] = qput(d)try:d = get("yeogi-test")q = 'label_values(up{%s}, hostname)' % Hfor v in d["templating"]["list"]:if v["name"] == "host":v["query"]["query"] = q; v["definition"] = qput(d)except urllib.error.HTTPError as e:print("테스트 현황 대시보드 없음, 건너뜀:", e.code)
EOF
```

> 비밀번호는 위에서 넣은 환경 변수 PW 로 읽는다. 스크립트 안에 적지 않는다

> rYdddlPWk 는 노드 대시보드, yeogi-test 는 테스트 현황 대시보드의 uid

2-10. 프론트 Nginx 프록시 설정

```bash
# 3000 포트를 다른 프로그램이 쓰는지 확인
[root@frontend ~]# ss -tlnp | grep ':3000'
# 프록시 설정 파일 작성
[root@frontend ~]# vi /etc/nginx/conf.d/grafana.conf
  > server {
  >     listen 3000;
  >     server_name _;
  >
  >     location / {
  >         proxy_pass http://10.10.56.107:3000;
  >         proxy_set_header Host              $http_host;
  >         proxy_set_header X-Real-IP         $remote_addr;
  >         proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
  >         proxy_set_header X-Forwarded-Proto $scheme;
  >     }
  >
  >     location /api/live/ {
  >         proxy_pass http://10.10.56.107:3000;
  >         proxy_http_version 1.1;
  >         proxy_set_header Upgrade    $http_upgrade;
  >         proxy_set_header Connection "upgrade";
  >         proxy_set_header Host       $http_host;
  >     }
  > }
# 문법 검사 후 적용
[root@frontend ~]# nginx -t
[root@frontend ~]# systemctl reload nginx
[root@frontend ~]# ss -tlnp | grep ':3000'
```

> 처음 listen 3001 로 두었을 때 Grafana 접속이 끊겼다. 3000 으로 바꾸고 방화벽도 3000 으로 바꿔해결한다

```text
지시어                                  역할
listen 3000                          프론트가 받는 포트
proxy_pass                           넘길 Grafana 주소
Host                                 원래 요청 주소 전달
X-Real-IP, X-Forwarded-For           실제 사용자 IP 전달
X-Forwarded-Proto                    원래 프로토콜 전달
Upgrade, Connection                  실시간 갱신용 WebSocket 유지 (/api/live/)
```

2-11. 프론트 SELinux 설정

```bash
# SELinux 상태 확인
[root@frontend ~]# getenforce
# 3000 포트 타입 확인
[root@frontend ~]# semanage port -l | grep -w 3000
# nginx 가 3000 을 쓰도록 타입 변경 (이미 정의된 포트라 -m)
[root@frontend ~]# semanage port -m -t http_port_t -p tcp 3000
# nginx 의 외부 연결 허용
[root@frontend ~]# setsebool -P httpd_can_network_connect 1
[root@frontend ~]# getsebool httpd_can_network_connect
# 재시작 후 확인
[root@frontend ~]# systemctl restart nginx
[root@frontend ~]# ss -tlnp | grep ':3000'
# 차단 기록 확인
[root@frontend ~]# ausearch -m avc -ts recent | tail -20
```

2-12. 프론트 방화벽 설정

```bash
# 3000 열기, 3001 회수
[root@frontend ~]# firewall-cmd --permanent --add-port=3000/tcp
[root@frontend ~]# firewall-cmd --permanent --remove-port=3001/tcp
[root@frontend ~]# firewall-cmd --reload
# 확인
[root@frontend ~]# firewall-cmd --list-ports
  > 80/tcp 443/tcp 3000/tcp
# 3001 SELinux 라벨 정리
[root@frontend ~]# semanage port -l | grep -w 3001
[root@frontend ~]# semanage port -d -t http_port_t -p tcp 3001
# 3001 설정이 남아 있는지 확인
[root@frontend ~]# grep -rn 3001 /etc/nginx/
```

> 출력이 없으면 정상

2-13. 데이터 수신 확인

```bash
# 서비스 상태
[root@monitoringserver ~]# systemctl is-active grafana-server prometheus loki
```

> active 3줄

```bash
# Grafana 상태
[root@monitoringserver ~]# curl -s localhost:3000/api/health
```

> "database": "ok"

```bash
# 메트릭을 보내는 서버
[root@monitoringserver ~]# curl -sG localhost:9090/api/v1/query --data-urlencode 'query=count by (hostname) (up)'
```

> frontend · backend · db1 · db2

```bash
# Prometheus hostname 목록
[root@monitoringserver ~]# curl -sG localhost:9090/api/v1/label/hostname/values
# Loki hostname 목록
[root@monitoringserver ~]# curl -s localhost:3100/loki/api/v1/label/hostname/values
```

> 4대 이름이 들어 있으면 정상

```bash
# 제외 서버 Alloy
[root@monitoringserver ~]# systemctl is-active alloy
[root@monitoringserver ~]# ssh root@10.10.56.106 'systemctl is-active alloy'
```

> inactive 2줄

2-14. 프록시 · 브라우저 접속 확인

```bash
# 모니터링 서버 자체
[root@monitoringserver ~]# curl -I http://localhost:3000/login
# 프론트 → 모니터링 직접 연결
[root@frontend ~]# curl -I http://10.10.56.107:3000/login
# 프록시 경유
[root@frontend ~]# curl -I http://10.10.0.231:3000/login
# 3001 차단 확인
[root@frontend ~]# curl -I --max-time 3 http://10.10.0.231:3001/
```

> Failed to connect 가 나오면 정상

- 브라우저 확인 순서
- 1. 브라우저에서 http://10.10.0.231:3000 접속 → 로그인 없이 Grafana 홈이 나온다
- 2. 주소창이 10.10.0.231:3000 으로 유지되는지 확인
- 3. 노드 대시보드 서버 목록에 frontend · backend · db1 · db2 만 나온다
- 4. Explore → Prometheus 에서 up 실행 → 4대 모두 1
- 5. Explore → Loki 에서 {hostname="frontend"} 실행 → 최근 로그가 나온다
- 6. Sign in 으로 admin 로그인한 뒤에도 주소가 유지된다
- 7. F12 → Network 에서 요청 주소가 모두 10.10.0.231:3000
2-15. 트러블슈팅

```text
증상                               원인                  조치
Failed to connect … after 0 ms   설정 수정 후 nginx 미적용   nginx -t && systemctl reload nginx
Port tcp/3000 already defined    3000 이 이미 다른 타입으로   semanage port -m -t http_port_t -p t
                                 등록됨                 cp 3000
502 Bad Gateway                  nginx 외부 연결 차단      setsebool -P httpd_can_network_conne
                                                     ct 1
화면 깨짐, 로그인 후 56.107 로 이동         root_url 미적용        grafana.ini 주석 제거 후 재시작
대시보드 값이 실시간으로 안 바뀜               WebSocket 설정 누락     /api/live/ 블록 추가
서버 목록에 monitoring, db1-backup    두 서버 Alloy 동작 중     Alloy 중지, 대시보드 변수 4대 제한
이 보임
admin 로그인 실패                     비밀번호 불일치            grafana cli 로 비밀번호 재설정
```

