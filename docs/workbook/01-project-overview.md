# Project Overview

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

## 1. 프로젝트 개요

- 「관광 및 축제 통합 검색 시스템」(서비스 이름 「여기갈까」)은 여러 사이트에 흩어진 관광지와 축제 정보를 한 웹사이트에서 검색하게 한 시스템입니다.
- 정형 데이터(CSV)는 MariaDB 에, 비정형 데이터(Open API 의 JSON)는 MongoDB 에 각각 수집 · 정제 ·저장하고, Backend 가 둘을 합쳐 보여 줍니다.
- 환경 : VirtualBox 7.2.20 가상 머신 8대, Rocky Linux 10.2 (SELinux Enforcing)
- 네트워크 : 서버망 10.10.56.x (enp0s8, 호스트 전용) · 사용자망 10.10.0.231 (Frontend 만) ·인터넷 NAT (enp0s3)
- 데이터 출처 : 공공데이터 포털, 한국관광공사
- 흐름 : 사용자 → Frontend(HTTPS 443) → Backend(8000) → DB1 MariaDB(3306) · DB2
MongoDB(27017)

- 감시 : 각 서버 Alloy → Monitoring 서버(Prometheus · Loki) → Grafana, 사용자는
http://10.10.0.231:3000 으로 확인

- 알림 : 각 서버 systemd 서비스가 끝나거나 실패하면 Slack Webhook 으로 전송 (채널 #tour-alert)

## 2. 서버 구성

```text
서버           호스트 이름             역할                       내부 IP            여는 포트 (허용 대상)
Frontend     frontend           Nginx + React 화면, Graf 10.10.56.100     80 · 443 (사용자), 300
                                ana 프록시                (외부 10.10.0.2    0 (Grafana 프록시)
                                                       31)
Backend      backendserver      FastAPI, 두 DB 를 조회해      10.10.56.101   8000 (Frontend 만)
                                합침
DB1          dbserver1          MariaDB tourdb Master,   10.10.56.102   3306 (Backend · DB1 S
                                정형(CSV)                                   lave)
DB2          dbserver2          MongoDB, 문서(API JSON), 10.10.56.103     27017 (Backend + 복제
                                rs0 멤버                                    멤버)
rs2          dbserver2rs2       MongoDB rs0 멤버           10.10.56.104   27017
rs3          dbserver2rs3       MongoDB rs0 멤버           10.10.56.105   27017
DB1 Slave    dbserver1backup    MariaDB Slave(읽기 전용)     10.10.56.106   3306 (Backend), 22 (D
· 백업                            + DB1 백업 원격 보관                            B1 백업 복사)
Monitoring   monitoringserver   Grafana · Prometheus ·   10.10.56.107   3000 · 9090 · 3100 ·
                                Loki · Tempo                              4317
```

> 포트마다 들어올 수 있는 서버를 하나로 좁혔다 (firewalld rich rule). 앞 서버가 뚫려도 뒤 서버로바로 못 간다.

> 5조가 받은 사용자망 IP 는 10.10.0.231 하나다. 그래서 밖에서 보이는 서버는 Frontend 뿐이다. Grafana 도 Frontend 의 3000 을 거쳐 본다.

> 호스트 이름 : dbserver1 · dbserver1backup, backendserver · dbserver2, monitoringserver

- DB1 장애 전환 방식 : Master .102 가 멈추면 Backend 가 읽기를 Slave .106 으로 돌리고, Master 가살아나면 다시 Master 로 돌아온다.
- Slave 를 Master 로 「승격」하지 않는다.
- 검색은 DB1 에 쓰지 않으므로(아래) 읽기만 돌려도 검색이 다 된다.
- 자세한 것은 DB1 32 · 33장 · 43~53쪽, Backend 17장 · 173쪽.
- 검색이 DB1 에 쓰는가 : 사이트에서 서울 검색 1번(Backend 로그 GET /api/search?sido_code=11200) 뒤 .102 의 GTID 0-1-3 · search_logs 100,000건 · 마지막 searched_at 2026-11-06 21:05 가그대로였다.
- 검색 때 DB1 에 쓰지 않는다.
- search_logs 는 9장 · 15쪽에서 넣어 둔 표본 자료다.

## 3. 핵심 시나리오

- 상황 : DB1 Master 장애, DB1 복제 끊김, DB2 Primary 장애, 검색 요청 몰림, 백업 · 수집 실패를 가정
- 감지 및 대응 : Slack 알림과 Grafana 로 이상을 감지하고, Backend 자동 전환 · rs0 선출로 검색 서비스를 이어 가는지 검증

```text
시나리오             상황                  감지                     조치                            관련 서버
① DB1 Master     DB1 .102 의 mariadb Backend 로그 「[Maria      Backend 가 같은 초에 106           DB1 · DB1 Sla
장애               를 멈춤 (11-13 19:48 DB 전환] master → sl       으로 읽기 전환, DB1 복구 뒤            ve · Backend
                 시험)                ave」, 106 Slave_IO C    자동 복귀. 약 2분 동안 188
                                    onnecting               건 요청 실패 0 (DB1 33장 ·
                                                            45쪽)
② DB1 복제 끊       106 이 DB1 변경을 못     106 repl-check 1분마     원인 확인 뒤 복제 다시 시작 DB1 Slave · D
김                받음 (시험 : STOP SL    다 → Slack 🚨 MariaD     → ✅ MariaDB복제 성공 알림 B1
                 AVE IO_THREAD)      B복제 실패                 (DB1 34장 · 53쪽)
③ DB2 Primary    DB2 .103 의 mongod   Backend tour-watch 1   rs0 가 남은 멤버 중 새 PRI DB2 · rs2 · r
장애               를 멈춤                분 감시 → Slack 🚨 r       MARY 를 뽑고, 복구 뒤 DB2     s3 · Backend
                                     s0 장애 + 🔄 PRIMARY      가 복귀 (DB2 Cluster 13-11
                                     변경 (알림 14-5 · 199      · 115쪽).
                                     쪽)
④ 검색 요청 몰        동시 사용자 10 → 50      Grafana CPU 그래프에       병목 서버와 회복 여부 확인.              Backend · Fro
림                → 100 → 200 (스트레    서 가장 먼저 꽉 차는                                         ntend · DB1 ·
                 스), 5 → 200 → 5     서버 = 병목 (부하테스                                        DB2
                 (스파이크)              트 0장 · 204쪽)
⑤ 백업 · 수집        DB1 물리 백업 또는 D      systemd OnFailure →    journalctl 로 원인 확인 뒤          DB1 · DB2
실패               B2 API 수집 서비스가      Slack 🚨 (알림 14-2       다시 실행 → ✅ 성공 알림.
                 실패                  · 196쪽 · 14-6 · 201
                                     쪽, DB1 31장 · 40쪽)
```

## 4. 기술 스택

```text
계층                             기술                                     판
Web · WAS                      Nginx · React (Vite) · OpenSSL         1.26.3 · 18.3 · 3.5.5
APP                            Python · FastAPI · Uvicorn · PyMySQL   3.12.15 · 0.162.0 · 0.54.0 ·
                               · PyMongo                              1.2.3 · 4.19.0
DataBase                       MariaDB · MongoDB                      10.11.18 · 8.0.34
Monitoring                     Prometheus · Loki · Grafana · Alloy    3.16.0 · 3.7.9 · 13.3.0 · 1.2
                                                                      1.3
Infrastructure                 Rocky Linux · VirtualBox (VM 8대) ·     10.2 · 7.2.20 · —
                               Slack (알림)
```

## 5. 서버 공통 준비

- 호스트 이름 · /etc/hosts · 시간 동기화 · 패키지 업데이트는 서버마다 그 파트의 1장에 있습니다(Backend 1장 · 119쪽, DB2 1장 · 56쪽, DB1 1장 · 8쪽 · 5장 · 11쪽).
- Backend 의 /etc/hosts 에는 6대(.100~.105)만 적혀 있습니다.
- .106 · .107 은 IP 숫자로 부릅니다(DB1 30장 · 38쪽 · 32장 · 43쪽, Monitoring 2-6 · 188쪽 · 2-10 · 191쪽).

## 6. 실제 진행 순서

- 파트끼리 서로 필요한 것이 있어서, 파트 번호 순서가 아니라 아래 순서로 진행합니다.

```text
단계   할 일                              워크북 위치                  이유
1    서버별 기본 설정 (호스트 이름 · ho           각 파트 1장                 모든 연결의 기준
     sts · 시간)
2    DB1 설치 · 계정 · 방화벽                3. DB1 1~7장 · 8~14쪽     Backend 가 붙을 대상이 먼저 있어야
                                                              함
3    DB2 설치 · 계정 · 인증                 4. DB2 1~5장 · 56~66쪽    같은 이유
4    DB1 CSV 적재 · 정제 · FK             3. DB1 8~28장 · 14~36    조회할 데이터 준비
                                      쪽
5    DB2 API 수집 · 정제 · 인덱스            4. DB2 6~11장 · 66~98    조회할 데이터 준비
                                      쪽
6    Backend (두 DB 연동 · API · syste   6. Backend 1~16장 · 11   두 DB 와 계정이 있어야 검증됨
     md)                              9~173쪽
7    Frontend (Nginx · SSL · 빌드 배     7. Frontend             Backend 의 /api 가 있어야 화면이 동
     포)                                                       작
8    백업 (DB1 논리 · 물리, DB2)            3. DB1 6장 · 12쪽 · 29    데이터가 있어야 백업 · 복원 시험 가능
                                      장 · 36쪽 · 30장 · 38쪽
                                      · 4. DB2 12장 · 98쪽
9    DB2 복제본 세트 rs0                   5. DB2 Cluster          DB2 를 복제해 rs2 · rs3 을 생성
10   DB1 Master → Slave 복제 + Backend 3. DB1 32 · 33장 · 43~    백업 서버 .106 과 DB1 물리 백업이 먼
     읽기 전환                           53쪽 · 6. Backend 17장     저 있어야 함
                                     · 173쪽
11   Slack 알림                         9. 알림 · 3. DB1 31장 · 수집 · 서비스 · 클러스터 · 백업이 있
                                      40쪽 · 34장 · 53쪽      어야 알릴 것이 있음
12   Monitoring                       8. Monitoring           감시할 서버가 다 있어야 함
13   부하테스트                            10. 부하테스트               Grafana 로 부하 구간을 보려면 감시가
                                                              먼저
```

