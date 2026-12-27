# 여기갈까 — 관광·축제 통합 검색 시스템

- 기간: 2026-11-05 ~ 11-16
- 팀: 4명
- 환경: VirtualBox 7.2.20 VM 8대, Rocky Linux 10.2 (SELinux Enforcing)

## 무엇을 만들었나

여러 사이트에 흩어진 관광지·축제 정보를 한 웹사이트에서 검색하는 서비스입니다.
정형 데이터(CSV)는 MariaDB에, 반정형 데이터(Open API JSON)는 MongoDB에 저장하고 백엔드가 둘을 합쳐 보여 줍니다.

## 전체 구성 (팀 작업)

```
사용자 → Frontend(Nginx + React, HTTPS 443) → Backend(FastAPI 8000) → DB1 MariaDB(3306)
                                                                    → DB2 MongoDB(27017, rs0 3대)
각 서버 Alloy → Monitoring(Prometheus · Loki · Tempo) → Grafana
systemd 서비스 성공/실패 → Slack 알림
```

| 서버 | 역할 | 담당 |
|---|---|---|
| Frontend | Nginx 1.26.3 + React 18.3, Grafana 프록시 | 팀원 |
| Backend | FastAPI 0.162.0, 두 DB 조회 후 합침 | 팀원 |
| **DB1 (Master)** | **MariaDB 10.11.18, 정형 데이터** | **김진형** |
| **DB1 Slave · 백업** | **읽기 전용 복제 서버 + 백업 원격 보관** | **김진형** |
| DB2, rs2, rs3 | MongoDB 8.0.34 replica set | 팀원 |
| Monitoring | Prometheus 3.16.0, Loki 3.7.9, Grafana 13.3.0 | 팀원 |

방화벽은 포트마다 들어올 수 있는 서버를 하나로 좁혔습니다(firewalld rich rule).

## 내 담당: DB1 MariaDB

DB1 서버의 구축과 아래 작업은 제가 했습니다. 발표에서는 정규화 설계 부분을 MariaDB를 같이 맡은 팀원이 설명했습니다.

| 단계 | 한 일 |
|---|---|
| 적재 | CSV 원본을 raw 테이블에 그대로 적재 (축제, 관광지, 입장객, 개최계획, 법정동 코드표) |
| 정제 | raw → 정제 테이블 4개. 제각각인 지역 이름을 법정동 코드로 통일, 축제 중복 제거 |
| 설계 | ERD 정규화 + FK |
| 인덱스 | 복합 인덱스 적용 전후를 같은 쿼리 100번 평균으로 비교 |
| 백업 | 논리 백업(매일) + 물리 백업(전체·증분) + 백업 서버로 원격 복사, systemd 타이머로 자동화, 결과를 Slack으로 알림 |
| 복제 | GTID 기반 Master → Slave 복제, 복제 상태를 1분마다 확인해 끊기면 Slack 알림 |
| 자동 전환 | Master가 멈추면 Backend가 읽기를 Slave로 돌리고, Master가 살아나면 되돌아옴 |

## 작업 문서

팀 워크북의 DB1 · MariaDB 파트(34개 장)에서 제 작업을 옮긴 것입니다. 명령마다 무엇을 하는지와 기대 결과가 붙어 있습니다.

| # | 문서 | 내용 |
|---|---|---|
| 01 | [정제와 ERD 정규화](docs/01-refine-erd.md) | raw → 정제 테이블 4개, 축제 중복 제거, ERD 정규화 + FK |
| 02 | [인덱스 성능 비교](docs/02-index.md) | 10만 건으로 복합 인덱스 전후 실행 계획과 시간 비교 |
| 03 | [물리 백업 · 자동화 · Slack 알림](docs/03-backup.md) | 전체 · 증분 · 차등 백업과 장애 복구, systemd 타이머, 백업 서버 원격 보관, 성공/실패 알림 |
| 04 | [Master → Slave 복제](docs/04-replication.md) | 바이너리 로그, 복제 전용 계정, 물리 백업으로 초기 데이터 이전, GTID |
| 05 | [Backend 자동 전환과 장애 전환 시험](docs/05-failover.md) | Master 장애 때 읽기를 Slave로 돌리는 방식과 시험 기록 |
| 06 | [복제 상태 Slack 알림](docs/06-replication-alert.md) | 1분마다 복제 상태 확인, 끊기면 알림 |

## 팀 워크북 전체 (팀 작업)

팀 4명이 같이 쓴 워크북(PDF 212쪽)을 파트별 문서로 옮겼습니다. 제 담당은 03번이고, 나머지는 팀원 작업입니다. 내부 IP는 `10.10.x.x`로 바꿔 적었고 캡처 그림은 넣지 않았습니다.

| # | 문서 | 담당 |
|---|---|---|
| 01 | [Project Overview](docs/workbook/01-project-overview.md) | 팀 |
| 02 | [DB Design](docs/workbook/02-db-design.md) | 팀 |
| 03 | [**DB1 · MariaDB**](docs/workbook/03-db1-mariadb.md) | **김진형** |
| 04 | [DB2 · MongoDB](docs/workbook/04-db2-mongodb.md) | 팀원 |
| 05 | [DB2 Cluster · rs0](docs/workbook/05-db2-cluster-rs0.md) | 팀원 |
| 06 | [Backend · FastAPI](docs/workbook/06-backend-fastapi.md) | 팀원 |
| 07 | [Frontend · Nginx + React](docs/workbook/07-frontend.md) | 팀원 |
| 08 | [Monitoring · Grafana](docs/workbook/08-monitoring-grafana.md) | 팀원 |
| 09 | [알림 · Slack](docs/workbook/09-alert-slack.md) | 팀 |
| 10 | [부하테스트](docs/workbook/10-loadtest.md) | 팀원 |
| 11 | [시연 가이드](docs/workbook/11-demo-guide.md) | 팀 |

## 결과 (측정값)

| 항목 | 값 | 측정 방법 |
|---|---|---|
| 검색 쿼리 1회 평균 | 15.34ms → 0.98ms (약 16배) | 같은 쿼리 100번 실행 평균, 인덱스 전후 (발표 자료) |
| 검색 쿼리 실행 계획 | 검사 행 99,638 → 4,048, 0.055초 → 0.006초 | 10만 건에서 `EXPLAIN`과 1회 실행 ([02 문서](docs/02-index.md)) |
| Master 장애 전환 | 약 2분 동안 요청 188번, 실패 0건 | Master의 mariadb를 멈춘 뒤 1초마다 요청 |

Slave를 Master로 승격하지 않고 읽기만 돌린 이유: 검색은 DB1에 쓰지 않는다는 것을 먼저 확인했기 때문입니다(검색 전후 GTID와 행 수가 그대로).

## 배운 것

- 개념보다 실행이 앞서서, 정규화와 인덱스의 의미는 발표 준비를 하면서야 이해했습니다. 이후 프로젝트에서는 설계를 먼저 했습니다.
- 작업마다 명령어와 결과를 기록해 둔 덕분에 문제가 생겼을 때 원인을 빨리 찾았습니다.
