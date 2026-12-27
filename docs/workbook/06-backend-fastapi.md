# Backend · FastAPI

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

- 기준: Rocky Linux 10.2 · Python 3.12.

## 0. 이 파트로 만드는 것

- Backend 서버(10.10.56.101:8000)에 FastAPI 서버를 세웁니다.
- 이 서버는 DB1(MariaDB)과 DB2(MongoDB)를 읽기 전용 계정 tour_reader 로 조회하고, 헬스 체크 · 통합 검색 · 상세 조회 API 로 결과를 JSON 으로 돌려줍니다.
- 8000번 포트는 Frontend(10.10.56.100)에서 오는 접속만 허용합니다.

```text
서버           이름                                               IP              포트
Frontend     frontend                                         10.10.56.10   —
                                                              0
Backend      backendserver.cloud.com (backendserver, backen   10.10.56.10   8000 (FastAPI · Uvicor
             d)                                               1               n)
DB1 MariaD   db1                                              10.10.56.10   3306
B                                                             2
DB2 MongoD   db2                                              10.10.56.10   27017
B                                                             3
```

- 프로젝트 폴더는 /opt/tour-backend 이고, 서비스 전용 계정 tourapp 의 홈 폴더입니다.
- 4장 · 124쪽에서 아래 구조를 만듭니다.
/opt/tour-backend

```text
├── main.py                프로그램 시작점
├── api/
│   ├── __init__.py
│   └── routes/
│       ├── __init__.py
│       ├── health.py      헬스 체크 (13장)
│       ├── search.py      통합 검색 (13장)
│       └── places.py      상세 조회 (13장)
├── config/
│   ├── __init__.py
│   └── settings.py        설정값 불러오기 (9장)
├── db/
│   ├── __init__.py        공통 오류 (10장)
│   ├── mariadb.py         DB1 연결 (10장)
│   └── mongodb.py         DB2 연결 (10장)
├── schemas/
│   ├── __init__.py
│   └── search.py          요청 · 응답 데이터 형식 (11장)
├── services/
│   ├── __init__.py
│   └── search.py          검색 로직 (12장)
├── logs/                  실행 로그
├── venv/                  가상환경 (3장)
├── .env                   DB 접속 정보 (8장)
├── .gitignore
└── requirements.txt       (8장)
```

## 1. 시스템 설정

### 1) 현재 상태 확인

```bash
# OS 버전을 확인한다
[root@backend ~]# cat /etc/rocky-release
```

> Rocky Linux release 10.2 이면 성공

```bash
# 네트워크 인터페이스와 IP 를 확인한다
[root@backend ~]# ip -br addr
```

> enp0s8 이 10.10.56.101 이면 성공

```bash
# 인터넷 연결을 확인한다
[root@backend ~]# ping -c 2 8.8.8.8
```

> NAT 어댑터가 켜져 있어야 한다

```bash
# 도메인 이름 해석을 확인한다
[root@backend ~]# ping -c 2 rockylinux.org
```

> dnf 가 저장소를 찾으려면 필요하다

```bash
# SELinux 상태를 확인한다
[root@backend ~]# getenforce
```

> Enforcing 을 유지한다

### 2) 패키지 업데이트

```bash
# 업데이트할 패키지 목록을 미리 확인한다
[root@backend ~]# dnf check-update
# 모든 패키지를 최신으로 업데이트한다
[root@backend ~]# dnf -y upgrade
# 재부팅이 필요한지 확인한다
[root@backend ~]# dnf needs-restarting -r
```

> 커널 등 핵심 패키지가 바뀌었는지 알려 준다

```bash
# 재시작한다
[root@backend ~]# reboot
```

### 3) 기본 도구 설치

```bash
# 기본 도구를 설치한다
[root@backend ~]# dnf -y install vim git curl nmap-ncat policycoreutils-python-utils bash-completion
```

> vim: 설정 파일 편집기

> git: 소스 코드 버전 관리

> curl: API 응답 확인 (/health 등)

> nmap-ncat: DB 포트 연결 확인 (nc 명령)

> policycoreutils-python-utils: SELinux 관리 도구 (semanage 명령)

> bash-completion: 명령어 Tab 자동완성

```bash
# 설치된 패키지를 확인한다
[root@backend ~]# rpm -q vim-enhanced git curl nmap-ncat policycoreutils-python-utils bash-completion
```

> 모두 버전이 출력되면 성공

### 4) 시간 설정

```bash
# 현재 시간대와 동기화 상태를 확인한다
[root@backend ~]# timedatectl
# 시간 동기화 패키지(chrony)를 설치한다
[root@backend ~]# dnf -y install chrony
```

> 이미 있으면 "Nothing to do"

```bash
# chronyd 를 시작하고 부팅 때 자동 실행되게 한다
[root@backend ~]# systemctl enable --now chronyd
# 시간대를 한국으로 설정한다
[root@backend ~]# timedatectl set-timezone Asia/Seoul
# NTP 자동 동기화를 켠다
[root@backend ~]# timedatectl set-ntp true
# 동기화 대상 서버 목록을 확인한다
[root@backend ~]# chronyc sources
```

> 맨 앞에 ^* 가 붙은 줄이 현재 기준 서버

```bash
# 최종 상태를 확인한다
[root@backend ~]# timedatectl
```

### 5) 호스트 이름 및 /etc/hosts 설정

```bash
# 현재 호스트 이름을 확인한다
[root@backend ~]# hostnamectl hostname
```

> backendserver 이면 성공

```bash
# 현재 /etc/hosts 내용을 확인한다
[root@backend ~]# cat /etc/hosts
# 다른 서버의 내부망 IP 와 이름을 /etc/hosts 에 추가한다
[root@backend ~]# cat >> /etc/hosts << 'EOF'
  >
  > # Tour Project 내부망
  > 10.10.56.100 frontend
  > 10.10.56.101 backendserver backend
  > 10.10.56.102 db1
  > 10.10.56.103 db2
<- 본문 다음 줄에 EOF 를 입력해 닫는다
# 추가된 내용을 확인한다
[root@backend ~]# cat /etc/hosts
# 이름으로 각 서버에 연결되는지 확인한다
[root@backend ~]# ping -c 1 frontend
[root@backend ~]# ping -c 1 db1
[root@backend ~]# ping -c 1 db2
# backend 줄에 전체 이름(backendserver.cloud.com)을 추가한다
[root@backend ~]# sed -i 's/^10.10.56.101 backendserver backend$/10.10.56.101   backends
erver.cloud.com backendserver backend/' /etc/hosts
# 수정된 줄을 확인한다
[root@backend ~]# grep 10.10.56.101 /etc/hosts
# 전체 이름이 내부망 IP 로 해석되는지 확인한다
[root@backend ~]# getent hosts backendserver.cloud.com
<- 10.10.56.101 이 나오면 성공

2. 방화벽 설정
1) 현재 방화벽 상태 확인
# 방화벽 서비스가 실행 중인지 확인한다
[root@backend ~]# systemctl is-active firewalld
<- active 이면 성공
# 부팅 때 자동 실행되는지 확인한다
[root@backend ~]# systemctl is-enabled firewalld
<- enabled 이면 성공
# 기본 zone 을 확인한다
[root@backend ~]# firewall-cmd --get-default-zone
# 인터페이스별로 어떤 zone 에 속하는지 확인한다
[root@backend ~]# firewall-cmd --get-active-zones
# 기본 zone 에서 현재 허용된 서비스 · 포트 · 규칙을 확인한다
[root@backend ~]# firewall-cmd --list-all
2) 불필요한 서비스 닫기
# 현재 public zone 에 허용된 서비스를 확인한다
[root@backend ~]# firewall-cmd --zone=public --list-services
  > cockpit dhcpv6-client ssh
# 웹 관리 도구 cockpit(9090)을 닫는다
[root@backend ~]# firewall-cmd --permanent --zone=public --remove-service=cockpit
<- Backend 에서 사용하지 않는다
# IPv6 DHCP 클라이언트를 닫는다
[root@backend ~]# firewall-cmd --permanent --zone=public --remove-service=dhcpv6-client
<- IPv4 고정 IP 만 사용한다
# 변경한 규칙을 적용한다
[root@backend ~]# firewall-cmd --reload
# 남은 서비스를 확인한다
[root@backend ~]# firewall-cmd --zone=public --list-services
<- ssh 만 남으면 성공

3) Frontend 전용 Port:8000 허용
# 8000번이 아직 아무 데도 열려 있지 않은지 확인한다
[root@backend ~]# firewall-cmd --zone=public --list-ports
<- 출력이 없으면 정상
# 출발지가 Frontend(10.10.56.100)이고 목적지 포트가 8000/tcp 인 접속만 허용한다
[root@backend ~]# firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4"source address="10.10.56.100" port port="8000" protocol="tcp" accept'
# 변경한 규칙을 적용한다
[root@backend ~]# firewall-cmd --reload
# 추가된 rich rule 을 확인한다
[root@backend ~]# firewall-cmd --zone=public --list-rich-rules

4) 최종 규칙 확인
# public zone 전체 설정을 확인한다
[root@backend ~]# firewall-cmd --zone=public --list-all
# 재부팅 후에도 유지되는 영구(permanent) 설정을 확인한다
[root@backend ~]# firewall-cmd --permanent --zone=public --list-all
# 현재 적용 중인 설정과 영구 설정이 같은지 비교한다
[root@backend ~]# diff <(firewall-cmd --zone=public --list-all) <(firewall-cmd --permanent --zone=public --list-all)
<- 출력이 없으면 같다

3. Python 설치
1) 현재 Python 상태 확인
# 기본 Python 버전을 확인한다
[root@backend ~]# python3 --version
<- 3.12.x 예상
# python3 실행 파일 위치를 확인한다
[root@backend ~]# which python3
# pip 설치 여부를 확인한다
[root@backend ~]# rpm -q python3-pip
# venv 모듈을 쓸 수 있는지 확인한다
[root@backend ~]# python3 -m venv --help | head -n 1
<- 도움말 첫 줄이 나오면 사용 가능
# 저장소에서 설치할 수 있는 다른 Python 버전을 확인한다 (참고용)
[root@backend ~]# dnf list available 'python3.1[0-9]' 2>/dev/null

2) Python 및 pip 설치
# pip 를 설치한다
[root@backend ~]# dnf -y install python3 python3-pip
<- python3 는 이미 있으므로 pip 만 새로 설치된다
# pip 설치를 확인한다
[root@backend ~]# rpm -q python3-pip
# pip 버전과 연결된 Python 버전을 확인한다
[root@backend ~]# pip3 --version
<- python 3.12 로 표시되면 성공

3) 서비스 전용 계정과 프로젝트 폴더 생성
# tourapp 계정이 아직 없는지 확인한다
[root@backend ~]# id tourapp
<- "no such user" 가 정상
# /opt 아래에 같은 이름의 폴더가 없는지 확인한다
[root@backend ~]# ls -ld /opt/tour-backend
<- "No such file" 이 정상
# 서비스 전용 계정을 만든다
[root@backend ~]# useradd -r -m -d /opt/tour-backend -s /sbin/nologin tourapp
<- -r : 시스템 계정 (일반 사용자 목록에 섞이지 않음)
<- -m : 홈 디렉터리 생성
<- -d : 홈 디렉터리 위치를 /opt/tour-backend 로 지정 (= 프로젝트 폴더)
<- -s /sbin/nologin : 이 계정으로는 로그인할 수 없음
# 계정 생성을 확인한다
[root@backend ~]# id tourapp
<- uid, gid 가 출력되면 성공
# 계정 정보를 확인한다
[root@backend ~]# getent passwd tourapp
<- 홈: /opt/tour-backend, 셸: /sbin/nologin
# 프로젝트 폴더 생성과 소유자를 확인한다
[root@backend ~]# ls -ld /opt/tour-backend
<- 소유자가 tourapp 이면 성공

4) 가상환경(venv) 생성
# 프로젝트 폴더로 이동한다
[root@backend ~]# cd /opt/tour-backend
# venv 폴더가 아직 없는지 확인한다
[root@backend ~]# ls -ld venv
<- "No such file" 이 정상
# Python 3.12 로 가상환경을 만든다
[root@backend ~]# python3 -m venv venv
<- venv 라는 폴더가 만들어진다
# 생성된 가상환경 구조를 확인한다
[root@backend ~]# ls venv
  > bin, include, lib, lib64, pyvenv.cfg
# 가상환경이 어떤 Python 을 기반으로 만들어졌는지 확인한다
[root@backend ~]# cat venv/pyvenv.cfg
# 가상환경을 활성화한다
[root@backend ~]# source venv/bin/activate
<- 프롬프트 앞에 (venv) 가 붙는다
# 지금 쓰는 python 이 가상환경의 것인지 확인한다
[root@backend ~]# which python
  > /opt/tour-backend/venv/bin/python
# 가상환경 안의 Python 버전을 확인한다
[root@backend ~]# python --version
<- 3.12.15

5) pip 업그레이드 및 최종 확인
# 가상환경이 켜져 있는지 확인한다
[root@backend ~]# which pip
  > /opt/tour-backend/venv/bin/pip
# 가상환경 안의 pip 버전을 확인한다 (업그레이드 전)
[root@backend ~]# pip --version
# 가상환경 안의 pip 를 최신 버전으로 업그레이드한다
[root@backend ~]# pip install --upgrade pip
<- OS 의 pip 에는 영향이 없다
# 업그레이드된 pip 버전을 확인한다
[root@backend ~]# pip --version
<- 경로가 /opt/tour-backend/venv/... 인지 확인한다
# 가상환경에 설치된 패키지 목록을 확인한다
[root@backend ~]# pip list
<- pip 정도만 있으면 정상

4. 프로젝트 구성
1) 현재 폴더 상태 확인
# 현재 위치를 확인한다
[root@backend ~]# pwd
  > /opt/tour-backend
# 숨김 파일까지 포함해 폴더 내용을 확인한다
[root@backend ~]# ls -la
<- venv 와 계정 기본 파일(.bashrc 등)만 있으면 정상
# tree 명령이 있는지 확인하고, 없으면 설치한다
[root@backend ~]# which tree || dnf -y install tree
<- 4) 에서 구조를 보기 좋게 출력할 때 쓴다

2) 모듈 폴더 생성
# 작업 위치를 확인한다
[root@backend ~]# cd /opt/tour-backend && pwd
  > /opt/tour-backend
# 명세서의 권장 모듈 폴더를 만든다
[root@backend ~]# mkdir -p api/routes services db schemas config logs
<- -p : 상위 폴더가 없으면 같이 만들고, 이미 있어도 오류가 없다
<- api/routes : API 주소별 처리 코드
<- services : 검색 로직
<- db : DB 연결 코드
<- schemas : 요청 · 응답 데이터 형식
<- config : 설정값 불러오기
<- logs : 실행 로그
# 생성된 폴더를 확인한다
[root@backend ~]# tree -d -L 2 -I venv
<- 숨김 파일과 venv 를 빼고 폴더만 2단계까지 출력한다

3) Python 파일 생성
# 작업 위치를 확인한다
[root@backend ~]# cd /opt/tour-backend && pwd
# 프로그램 시작점 파일을 만든다
[root@backend ~]# touch main.py
# 설정값 불러오기 파일을 만든다 (9장 · 135쪽)
[root@backend ~]# touch config/settings.py
# DB 연결 파일을 만든다 (10장 · 138쪽)
[root@backend ~]# touch db/mariadb.py db/mongodb.py
# 요청 · 응답 데이터 형식 파일을 만든다 (11장 · 142쪽)
[root@backend ~]# touch schemas/search.py
# 검색 로직 파일을 만든다 (12장 · 146쪽)
[root@backend ~]# touch services/search.py
# API 주소별 처리 파일을 만든다 (13장 · 153쪽): 헬스 체크, 통합 검색, 상세 조회
[root@backend ~]# touch api/routes/health.py api/routes/search.py api/routes/places.py
# 각 폴더를 Python 패키지로 인식시키는 빈 파일을 만든다
[root@backend ~]# touch api/__init__.py api/routes/__init__.py config/__init__.py \
      db/__init__.py schemas/__init__.py services/__init__.py
<- 이 파일이 있어야 "from db.mariadb import ..." 같은 import 가 된다
# 생성된 파일을 확인한다 (venv 제외)
[root@backend ~]# tree -I venv

4) 최종 구조 확인
# 작업 위치를 확인한다
[root@backend ~]# cd /opt/tour-backend && pwd
# .py 파일 개수를 확인한다 (venv 제외)
[root@backend ~]# find . -path ./venv -prune -o -name "*.py" -print | wc -l
<- 17 이 나오면 성공
# 모든 파일이 빈 파일인지 확인한다
[root@backend ~]# find . -path ./venv -prune -o -name "*.py" -size +0 -print
<- 크기 0 이 아닌 파일이 있으면 출력된다. 출력이 없어야 정상
# SELinux 보안 라벨을 확인한다
[root@backend ~]# ls -Zd /opt/tour-backend /opt/tour-backend/main.py
<- usr_t 또는 비슷한 라벨이면 정상, user_home_t 면 안 된다
# Git 에 올리지 않을 파일 목록(.gitignore)을 만든다
[root@backend ~]# cat > .gitignore << 'EOF'
  > venv/
  > .env
  > logs/
  > __pycache__/
  > *.pyc
<- 본문 다음 줄에 EOF 를 입력해 닫는다
<- venv/ : 가상환경 (requirements.txt 로 다시 만들 수 있음)
<- .env : DB 비밀번호가 들어갈 파일
<- logs/ : 실행 로그
<- __pycache__ : Python 이 자동으로 만드는 캐시
# .gitignore 내용을 확인한다
[root@backend ~]# cat .gitignore
# 최종 구조를 확인한다 (숨김 파일 중 .gitignore 도 보이게)
[root@backend ~]# tree -a -I 'venv|.mozilla|.bash*|.z*'

5. FastAPI 설치
1) 설치 전 확인
# 작업 위치를 확인한다
[root@backend ~]# cd /opt/tour-backend && pwd
# 가상환경이 켜져 있는지 확인한다
[root@backend ~]# which pip
  > /opt/tour-backend/venv/bin/pip
# FastAPI, Uvicorn 이 아직 없는지 확인한다
[root@backend ~]# pip show fastapi uvicorn
<- "not found" 경고가 나오면 정상
# 8000번 포트를 다른 프로그램이 쓰고 있지 않은지 확인한다
[root@backend ~]# ss -tlnp | grep ':8000'
<- 출력이 없어야 정상
# PyPI(패키지 저장소)에 접속되는지 확인한다
[root@backend ~]# curl -sI https://pypi.org/simple/fastapi/ | head -1
<- HTTP/2 200 이 나오면 정상

2) FastAPI · Uvicorn 설치
# 가상환경이 켜져 있는지 다시 확인한다
[root@backend ~]# which pip
  > /opt/tour-backend/venv/bin/pip
# FastAPI 와 Uvicorn 을 설치한다
[root@backend ~]# pip install fastapi "uvicorn[standard]"
<- fastapi : API 프레임워크
<- "uvicorn[standard]" : 웹 서버 + 성능 향상 부가 기능(uvloop, httptools 등)
<- 대괄호를 셸이 잘못 해석하지 않도록 큰따옴표로 감싼다
# 설치된 버전을 확인한다
[root@backend ~]# pip show fastapi uvicorn | grep -E "^(Name|Version|Location)"
# 함께 설치된 의존 패키지 목록을 확인한다 (pydantic, starlette 등)
[root@backend ~]# pip list

3) main.py 기본 작성
# 작업 위치를 확인한다
[root@backend ~]# cd /opt/tour-backend && pwd
# main.py 가 비어 있는지 확인한다
[root@backend ~]# wc -c < main.py
<- 0 이 나오면 정상
# /opt/tour-backend/main.py 를 작성한다
[root@backend ~]# cat > main.py << 'EOF'
  > # FastAPI 클래스 불러오기
  > from fastapi import FastAPI
  >
  > # FastAPI 앱 생성 (title은 /docs 문서 화면에 표시되는 이름)
  > app = FastAPI(
  >     title="Tour Search API",
  >     description="관광 및 축제 통합 검색 시스템 Backend API",
  >     version="0.1.0",
  > )
  >
  >
  > # GET /health : 서버가 살아 있는지 확인하는 주소
  > @app.get("/health")
  > def health():
  >     # 정상이면 {"status": "ok"}를 JSON으로 응답
  >     return {"status": "ok"}
<- 본문 다음 줄에 EOF 를 입력해 닫는다
# 작성된 내용을 확인한다
[root@backend ~]# cat main.py

4) 설치 확인
# 작업 위치를 확인한다
[root@backend ~]# cd /opt/tour-backend && pwd
# main.py 문법 오류를 확인한다
[root@backend ~]# python -m py_compile main.py
<- 출력이 없으면 정상
# main.py 를 불러와서 앱 이름과 버전을 확인한다
[root@backend ~]# python -c "import main; print(main.app.title, main.app.version)"
  > Tour Search API 0.1.0
# 앱에 등록된 주소 목록을 확인한다
[root@backend ~]# python -c "import main; [print(r.path) for r in main.app.routes]"
<- /health 와 FastAPI 기본 주소(/docs, /openapi.json 등)가 나온다
# uvicorn 실행 파일 위치와 버전을 확인한다
[root@backend ~]# which uvicorn
[root@backend ~]# uvicorn --version
<- 15장 · 166쪽 systemd 에서 이 경로를 쓴다
# py_compile 이 만든 캐시 폴더를 정리한다
[root@backend ~]# rm -rf __pycache__
<- .gitignore 에 있지만 깔끔하게 지운다

6. MariaDB 연동
- 이 장의 5) · 6) · 7) · 8) 절은 10장 · 138쪽의 연결 모듈(db/mariadb.py, db/mongodb.py)을 쓰므로 10장 · 138쪽을 마친 뒤에 실행합니다.
- 여러 줄로 된 python -c "..." 와 mysql -e "..." 는 첫 줄부터 닫는 따옴표 줄까지가 한 명령입니다.
1) DB1 준비 상태 확인
# DB1 이름이 내부망 IP 로 해석되는지 확인한다
[root@backend ~]# getent ahostsv4 db1 | head -1
<- 10.10.56.102 가 나오면 성공
# DB1 서버에 네트워크로 연결되는지 확인한다
[root@backend ~]# ping -c 2 db1
# DB1 의 3306 포트에 접속되는지 확인한다
[root@backend ~]# nc -zv -w 3 db1 3306
<- -z : 데이터를 보내지 않고 연결만 확인
<- -v : 결과를 자세히 출력
<- -w 3 : 3초 안에 응답이 없으면 포기

2) MariaDB 클라이언트 설치
# 인터넷 연결을 확인한다
[root@backend ~]# ping -c 2 rockylinux.org
<- dnf 가 저장소에 접속하려면 필요하다
# MariaDB 클라이언트가 이미 설치되어 있는지 확인한다
[root@backend ~]# rpm -q mariadb
<- "not installed" 면 설치가 필요하다
# MariaDB 클라이언트를 설치한다
[root@backend ~]# dnf -y install mariadb
<- mysql, mariadb 명령이 생긴다. DB 서버는 설치하지 않는다
# 설치를 확인한다
[root@backend ~]# rpm -q mariadb
# 클라이언트 명령 위치를 확인한다
[root@backend ~]# which mysql mariadb
  > /usr/bin/mysql, /usr/bin/mariadb
# 클라이언트 버전을 확인한다
[root@backend ~]# mysql --version
# DB 서버(mariadb-server)는 설치되지 않았는지 확인한다
[root@backend ~]# rpm -q mariadb-server
<- "not installed" 가 정상

3) PyMySQL 설치
# 작업 위치를 확인한다
[root@backend ~]# cd /opt/tour-backend && pwd
# 가상환경이 켜져 있는지 확인한다
[root@backend ~]# which pip
  > /opt/tour-backend/venv/bin/pip
# PyMySQL 이 아직 없는지 확인한다
[root@backend ~]# pip show pymysql
<- "not found" 경고가 정상
# PyMySQL 을 설치한다
[root@backend ~]# pip install pymysql
<- 가상환경 안에만 설치된다
# 설치된 버전과 위치를 확인한다
[root@backend ~]# pip show pymysql | grep -E "^(Name|Version|Location)"
<- Location 이 /opt/tour-backend/venv/... 이면 성공
# Python 에서 불러와지는지 확인한다
[root@backend ~]# python -c "import pymysql; print(pymysql.__version__)"
<- 버전이 출력되면 정상
# OS Python 에는 설치되지 않았는지 확인한다
[root@backend ~]# /usr/bin/python3 -c "import pymysql" 2>&1 | tail -1
<- ModuleNotFoundError 가 나오면 정상

4) 명령줄로 DB1 접속 확인
# tour_reader 로 DB1 의 tourdb 에 로그인해서 접속 정보, 권한, 테이블 목록을 확인한다
[root@backend ~]# mysql -h db1 -u tour_reader -p tourdb -e "
SELECT CURRENT_USER() AS 접속계정, DATABASE() AS 현재DB, VERSION() AS 버전;
SHOW GRANTS;
SHOW TABLES;
"
<- 비밀번호를 물으면 직접 정한 비밀번호를 입력한다

5) Python 으로 DB1 접속 확인
# 프로젝트 폴더로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
<- config, db 패키지를 찾으려면 이 위치여야 한다
# 10장 · 138쪽의 db/mariadb.py 로 DB1 에 접속해서 접속 정보, 문자셋, 한글을 확인한다
[root@backend ~]# python -c "
from db import mariadb
row = mariadb.fetch_one('SELECT CURRENT_USER() AS user, DATABASE() AS db, VERSION() AS version, @@character_set_connection AS charset, %s AS korean', ('한글 테스트',))for k, v in row.items(): print(f'{k:8} = {v}')print('ping     =', mariadb.ping())
print('tables   =', mariadb.fetch_all('SHOW TABLES'))
"
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__ config/__pycache__

6) 읽기 전용 권한 확인
# 프로젝트 폴더로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
# tour_reader 로 테이블 만들기를 시도해서 거부되는지 확인한다
[root@backend ~]# python -c "
import pymysql
from db import mariadb, DBConnectionError
try:
     mariadb.fetch_all('CREATE TABLE permission_test (id INT)')
     print('경고: 테이블 생성이 허용됨 → DB1 담당자에게 권한 확인 요청')
except DBConnectionError as e:
     print('예상과 다름: 연결 오류로 처리됨 →', e)
except pymysql.MySQLError as e:
     print('정상: 쓰기 거부됨 →', type(e).__name__, e.args)
"
<- 「정상: 쓰기 거부됨」 이 나오면 성공
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__ config/__pycache__

7) DB1 데이터 및 인덱스 확인
- DB1 의 테이블 · 열 · 인덱스를 읽기 전용 계정으로 확인하고, DB2 와 시군구 코드가 맞는지 비교합니다.
- 비밀번호를 물으면 직접 정한 비밀번호를 입력합니다.
# DB1 에 tour_reader 로 접속해 ①~③ 을 확인한다
[root@backend ~]# mariadb -h 10.10.56.102 -u tour_reader -p tourdb --table -e "
-- ① 테이블·뷰 목록과 대략의 행 수 (InnoDB 추정값)
SELECT TABLE_NAME, TABLE_TYPE, TABLE_ROWS, TABLE_COMMENT
  FROM information_schema.TABLES WHERE TABLE_SCHEMA='tourdb' ORDER BY TABLE_NAME;
-- ② 정제 테이블(raw_ 제외)의 열 이름:형식 (순서대로)
SET SESSION group_concat_max_len = 20000;
SELECT TABLE_NAME,
       GROUP_CONCAT(CONCAT(COLUMN_NAME, ':', COLUMN_TYPE) ORDER BY ORDINAL_POSITION SEPARATO
R ', ') AS columns
  FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA='tourdb' AND TABLE_NAME NOT LIKE 'raw\_%'
 GROUP BY TABLE_NAME;
-- ③ 정제 테이블의 인덱스 (이름, 고유 여부, 열 순서, 종류)
SELECT TABLE_NAME, INDEX_NAME, IF(NON_UNIQUE=0,'UNIQUE','') AS uniq,
       GROUP_CONCAT(COLUMN_NAME ORDER BY SEQ_IN_INDEX) AS cols, INDEX_TYPE
  FROM information_schema.STATISTICS
 WHERE TABLE_SCHEMA='tourdb' AND TABLE_NAME NOT LIKE 'raw\_%'
 GROUP BY TABLE_NAME, INDEX_NAME, NON_UNIQUE, INDEX_TYPE
 ORDER BY TABLE_NAME, INDEX_NAME;"
# DB1 의 새 열 · 인덱스와 광주 · 인천 코드를 확인한다 (①②)
[root@backend ~]# mariadb -h 10.10.56.102 -u tour_reader -p tourdb --table -e "
-- ① 새 열 3개가 4개 테이블에 보이는지
SELECT TABLE_NAME, GROUP_CONCAT(CONCAT(COLUMN_NAME,':',COLUMN_TYPE) ORDER BY ORDINAL_POSITION) colsFROM information_schema.COLUMNS WHERE TABLE_SCHEMA='tourdb'AND COLUMN_NAME IN ('name_key','sido_code','sigungu_code') GROUP BY TABLE_NAME;SELECT TABLE_NAME, INDEX_NAME, GROUP_CONCAT(COLUMN_NAME ORDER BY SEQ_IN_INDEX) cols, INDEX_TYPEFROM information_schema.STATISTICS WHERE TABLE_SCHEMA='tourdb'AND INDEX_NAME IN ('idx_code','idx_sigungu_key','idx_sigungu_date','idx_key_ym','idx_key_plan','ft_description')GROUP BY TABLE_NAME, INDEX_NAME, INDEX_TYPE;-- ② 광주권 구(전남광주 12 중 '구')와 인천(28) 코드: 관광지·축제 수SELECT 'place' t, sido_code, sigungu, sigungu_code, COUNT(*) n FROM placesWHERE (sido_code='12' AND sigungu LIKE '%구') OR sido_code='28' GROUP BY 1,2,3,4UNION ALLSELECT 'festival', sido_code, sigungu, sigungu_code, COUNT(*) FROM festivalsWHERE (sido_code='12' AND sigungu LIKE '%구') OR sido_code='28' GROUP BY 1,2,3,4 ORDER BY1,4;"
# ③ 준비: DB1 관광지 · 축제의 (시군구 코드, name_key)를 임시 파일로 받는다
[root@backend ~]# mariadb -h 10.10.56.102 -u tour_reader -p tourdb -N -B -e "
SELECT 'P', sigungu_code, name_key, name FROM places
UNION ALL SELECT 'F', sigungu_code, name_key, name FROM festivals" > /tmp/db1_keys.tsv
<- 비밀번호를 한 번 더 입력한다
# 받은 줄 수를 확인한다
[root@backend ~]# wc -l /tmp/db1_keys.tsv
# ③④ DB2 와 비교한다: 같은 장소 수, DB2 에 없는 DB1 시군구 코드, DB2 의 인천 · 광주권 코드
[root@backend ~]# python - <<'EOF'
  > import collections
  > from db.mongodb import get_db
  > db = get_db()
  > rows = [l.rstrip("\n").split("\t") for l in open("/tmp/db1_keys.tsv", encoding="utf-8")]
  > d2 = {t: {(d.get("sigungu_code"), d.get("name_key")) for d in db[c].find({}, {"sigungu_code": 1, "name_key": 1})}
  >       for t, c in (("P", "places"), ("F", "festivals"))}
  > codes2 = set(db.places.distinct("sigungu_code")) | set(db.festivals.distinct("sigungu_code"))
  > for t, label in (("P", "관광지"), ("F", "축제")):
  >     r = [x for x in rows if x[0] == t]
  >     print("③", label, "DB1", len(r), "| DB2와 같은 장소", sum((x[1], x[2]) in d2[t] for x
  in r))
  > miss = collections.Counter(x[1] for x in rows if x[1] != "NULL" and x[1] not in codes2)
  > print("④ DB2에 없는 DB1 시군구 코드(행 수)", miss.most_common())
  > q = lambda f: sorted({(d["sigungu_code"], d["sigungu"]) for d in db.places.find(f, {"sigungu_code": 1, "sigungu": 1})})
  > print("④ DB2 인천", q({"sido_code": "28"}))
  > print("④ DB2 광주권", q({"sido_code": "12", "sigungu": {"$regex": "구$"}}))
<- 본문 다음 줄에 EOF 를 입력해 닫는다. EOF 줄까지 한 번에 붙여 넣는다
# 임시 파일을 지운다
[root@backend ~]# rm -f /tmp/db1_keys.tsv
# (13-4 준비, 읽기만) 라우트 파일이 비어 있는지, main.py 의 import · 라우터 줄을 확인한다
[root@backend ~]# wc -l api/routes/*.py main.py
[root@backend ~]# grep -n "import\|include_router" main.py

8) 구 코드 수정 SQL
- 7) 의 ④ 에서 DB1 에 시 단위 코드로 들어간 12곳(수원시 · 성남시 · 안양시 · 부천시 · 안산시 · 고양시 · 용인시 · 청주시 · 천안시 · 포항시 · 창원시 · 전주시)이 확인되었습니다.
- Backend 에서 DB2 의 코드표를 읽어 DB1 용 수정 SQL 파일 /root/db1_gu_fix.sql 을 만들고 DB1 서버로 보냅니다.
- SQL 을 만드는 파이썬 스크립트는 60줄이 넘어 전문을 싣지 않습니다.
- 스크립트(python - <<'PYEOF' … PYEOF, PYEOF 줄까지 한 번에 붙여 넣기)가 하는 일:
- SI : 시 단위 코드 12개와 시 이름의 대응표 (41110 수원시 … 52110 전주시)
- DB2 조회 : places · festivals 에서 위 12곳의 앞 4자리로 시작하는 시군구 코드와 이름을 모음
- rows : (구 코드, 시 코드, 시 이름, 구 이름, 전체 이름) 목록을 만들고, 이름이 시 이름으로 시작하지 않으면 「이름 확인 필요」로 출력
- cond : 시 코드가 같고 도로명 · 지번 주소(공백 제거)에 「시+구」가 들어 있는 행을 고르는 조건
- 만들어지는 SQL 의 단계 : 0) 대응표 tmp_gu_map 생성 → 1) 바꾸기 전 시 코드로 남은 행 수 → 2) 한트랜잭션으로 places · festivals 는 주소 기준, place_visitors 는 연결된 place_id 의 코드로UPDATE → 3) 바꾼 뒤 남은 행 수 → 4) 구 코드로 바뀐 관광지 · 축제 수 → 5) 대응표 삭제
- 바꾼 뒤에도 주소에 구가 없는 행, place_id 없는 입장객, 개최계획은 시 코드로 남는 것이 정상
# DB2 코드표로 DB1 용 SQL 파일을 만든다
[root@backend ~]# python - <<'PYEOF'
<- 끝나면 「6-8 SQL 파일 작성 완료」 가 출력된다
# 만든 파일의 줄 수와 대응표 앞부분을 확인한다
[root@backend ~]# wc -l /root/db1_gu_fix.sql
[root@backend ~]# sed -n '9,14p' /root/db1_gu_fix.sql
# DB1 서버로 보낸다
[root@backend ~]# scp /root/db1_gu_fix.sql root@10.10.56.102:/root/
<- DB1 root 비밀번호(직접 정한 비밀번호)를 입력한다
<- DB1 에서 실행: mariadb -u root -p tourdb --table < db1_gu_fix.sql (프롬프트가 db1 인지 확인)

7. MongoDB 연동
- 이 장의 3) · 4) · 5) 절도 10장 · 138쪽의 db/mongodb.py 를 쓰므로 10장 · 138쪽을 마친 뒤에 실행합니다.
1) DB2 준비 상태 확인
# 지금 접속한 서버가 Backend 인지 확인한다
[root@backend ~]# hostname
  > backendserver.cloud.com
# DB2 이름이 내부망 IP 로 해석되는지 확인한다
[root@backend ~]# getent ahostsv4 db2 | head -1
<- 10.10.56.103 이 나오면 성공
# DB2 서버에 네트워크로 연결되는지 확인한다
[root@backend ~]# ping -c 2 db2
# DB2 의 27017 포트에 접속되는지 확인한다
[root@backend ~]# nc -zv -w 3 db2 27017
<- -z : 데이터를 보내지 않고 연결만 확인
<- -v : 결과를 자세히 출력
<- -w 3 : 3초 안에 응답이 없으면 포기

2) PyMongo 설치
# 작업 위치로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
# 작업 환경을 확인한다
[root@backend ~]# hostname; whoami; pwd
  > backendserver / root / /opt/tour-backend
# 가상환경이 켜져 있는지 확인한다
[root@backend ~]# which pip
  > /opt/tour-backend/venv/bin/pip
# PyMongo 가 아직 없는지 확인한다
[root@backend ~]# pip show pymongo
<- "not found" 경고가 정상
# PyMongo 를 설치한다
[root@backend ~]# pip install pymongo
<- MongoDB 용 Python 드라이버. dnspython 이 함께 설치된다
# 설치된 버전과 위치를 확인한다
[root@backend ~]# pip show pymongo | grep -E "^(Name|Version|Location)"
<- Location 이 /opt/tour-backend/venv/... 이면 성공
# Python 에서 불러와지는지 확인한다
[root@backend ~]# python -c "import pymongo; print(pymongo.version)"
<- 버전이 출력되면 정상
# OS Python 에는 설치되지 않았는지 확인한다
[root@backend ~]# /usr/bin/python3 -c "import pymongo" 2>&1 | tail -1
<- ModuleNotFoundError 가 정상

3) Python 으로 DB2 접속 확인
# 프로젝트 폴더로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
<- config, db 패키지를 찾으려면 이 위치여야 한다
# 10장 · 138쪽의 db/mongodb.py 로 DB2 에 접속해서 로그인 계정, 버전, DB 이름, 컬렉션 목록을 확인한다
[root@backend ~]# python -c "
from db import mongodb
db = mongodb.get_db()
auth = db.command('connectionStatus')['authInfo']['authenticatedUsers']
print('로그인 계정 :', auth)
print('서버 버전      :', mongodb.get_client().server_info()['version'])
print('DB 이름       :', db.name)
print('컬렉션 목록 :', db.list_collection_names())
print('ping        :', mongodb.ping())
mongodb.close()
"
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__ config/__pycache__

4) 읽기 전용 권한 확인
# tour_reader 로 문서 하나를 쓰려고 시도해서 거부되는지 확인한다
[root@backend ~]# python -c "
from pymongo.errors import OperationFailure
from db import mongodb, DBConnectionError
try:
     mongodb.get_db()['permission_test'].insert_one({'test': 1})
     print('경고: 쓰기가 허용됨 → DB2의 tour_reader 권한 확인 필요')
except OperationFailure as e:
     err = mongodb._to_connection_error(e)
     print('정상: 쓰기 거부됨 → 코드', e.code, e.details.get('codeName'))
     print('연결 오류로 분류되는가 :', isinstance(err, DBConnectionError))
mongodb.close()
"
<- 「정상: 쓰기 거부됨」 이 나오면 성공
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__ config/__pycache__

5) 데이터 및 인덱스 확인
# 서버를 확인한 뒤 프로젝트 폴더로 이동하고 가상환경을 켠다
[root@backend ~]# hostname; cd /opt/tour-backend && source venv/bin/activate && pwd
<- hostname 이 backendserver.cloud.com 인지 확인한다
# Backend 계정(tour_reader)으로 DB2 의 컬렉션별 문서 수, 필드 이름, 인덱스를 확인한다
[root@backend ~]# python -c "
from db import mongodb
db = mongodb.get_db()
for name in ['places', 'festivals', 'place_congestion']:
    col = db[name]
    doc = col.find_one() or {}
    print('■', name, '| 문서 수:', col.count_documents({}))
    print(' 필드 :', sorted(doc.keys()))
    print(' 인덱스:', [i['name'] for i in col.list_indexes()])
print('■ 전체 컬렉션:', sorted(db.list_collection_names()))
mongodb.close()
"
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__ config/__pycache__

8. 환경변수 설정
1) 설치 전 확인
# 작업 위치로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
# 작업 환경을 확인한다
[root@backend ~]# hostname; whoami; pwd
  > backendserver.cloud.com / root / /opt/tour-backend
# 가상환경이 켜져 있는지 확인한다
[root@backend ~]# which pip
  > /opt/tour-backend/venv/bin/pip
# python-dotenv 설치 여부를 확인한다
[root@backend ~]# pip show python-dotenv | grep -E "^(Name|Version)"
<- 5장 · 126쪽에서 uvicorn 과 함께 이미 설치됨 (1.2.4)
# pydantic-settings 설치 여부를 확인한다
[root@backend ~]# pip show pydantic-settings
<- "not found" 경고가 정상
# .env 파일이 아직 없는지 확인한다
[root@backend ~]# ls -l .env
<- "No such file" 이 정상
# .gitignore 에 .env 가 들어 있는지 확인한다
[root@backend ~]# grep -x ".env" .gitignore
<- .env 줄이 출력되면 성공

2) pydantic-settings 설치
# 작업 위치로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
# 작업 환경을 확인한다
[root@backend ~]# hostname; whoami; pwd
  > backendserver.cloud.com / root / /opt/tour-backend
# 가상환경이 켜져 있는지 확인한다
[root@backend ~]# which pip
  > /opt/tour-backend/venv/bin/pip
# pydantic-settings 를 설치한다
[root@backend ~]# pip install pydantic-settings
<- 가상환경 안에만 설치된다
# 설치된 버전과 위치를 확인한다
[root@backend ~]# pip show pydantic-settings | grep -E "^(Name|Version|Location)"
<- Location 이 /opt/tour-backend/venv/... 이면 성공
# Python 에서 불러와지는지 확인한다
[root@backend ~]# python -c "from pydantic_settings import BaseSettings; print('OK')"
<- 오류 없이 OK 가 출력되면 정상

3) .env 파일 작성
- 비밀번호 자리에는 DB1 · DB2 에서 tour_reader 계정을 만들 때 직접 정한 비밀번호를 넣습니다.
- 이 값은 문서에 적지 않습니다.
# 작업 위치로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
# 작업 환경을 확인한다
[root@backend ~]# hostname; whoami; pwd
  > backendserver.cloud.com / root / /opt/tour-backend
# /opt/tour-backend/.env 파일을 작성한다
[root@backend ~]# ( umask 077; cat > .env << 'EOF'
  > # ===== DB1 : MariaDB =====
  > MARIADB_HOST=10.10.56.102
  > MARIADB_PORT=3306
  > MARIADB_USER=tour_reader
  > MARIADB_PASSWORD="직접 정한 비밀번호"
  > MARIADB_DB=tourdb
  >
  > # ===== DB2 : MongoDB =====
  > MONGO_HOST=10.10.56.103
  > MONGO_PORT=27017
  > MONGO_USER=tour_reader
  > MONGO_PASSWORD="직접 정한 비밀번호"
  > MONGO_DB=tourdb
  > # 계정이 등록된 DB (tour_reader면 tourdb, DB root면 admin)
  > MONGO_AUTH_SOURCE=tourdb
<- 본문 다음 줄에 EOF 를 입력하고, 그 다음 줄에 ) 를 입력해 닫는다
<- ( umask 077; ... ) : 파일을 만드는 순간부터 root 만 읽을 수 있게 만든다
<- 'EOF'(따옴표 포함) : 셸이 # 이나 $ 같은 문자를 해석하지 않고 그대로 저장한다
<- 비밀번호는 큰따옴표로 감싼다 (기호가 주석으로 해석되지 않도록)
# 작성된 내용을 확인한다
[root@backend ~]# cat .env
# python-dotenv 가 값을 올바르게 읽는지 확인한다
[root@backend ~]# python -c "
from dotenv import dotenv_values
v = dotenv_values('.env')
for k in v: print(f'{k:18} = {v[k]!r}')
"
<- 비밀번호가 직접 정한 값 그대로 나오면 정상

4) .env 권한 설정
# 작업 위치로 이동한다
[root@backend ~]# cd /opt/tour-backend
# 현재 권한과 소유자를 확인한다
[root@backend ~]# ls -l .env
<- -rw------- root root 예상
# 소유자를 서비스 계정 tourapp 으로 바꾼다
[root@backend ~]# chown tourapp:tourapp .env
<- 15장 · 166쪽에서 API 서버가 tourapp 으로 실행된다
# 소유자만 읽기 · 쓰기 할 수 있게 권한을 설정한다
[root@backend ~]# chmod 600 .env
<- 그룹 · 다른 사용자는 접근할 수 없다
# 변경 결과를 확인한다
[root@backend ~]# ls -l .env
<- -rw------- tourapp tourapp 이면 성공
# SELinux 보안 라벨을 확인한다
[root@backend ~]# ls -Z .env
<- usr_t 계열이면 정상

5) requirements.txt 저장
# 작업 위치로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
# 작업 환경을 확인한다
[root@backend ~]# hostname; whoami; pwd
  > backendserver.cloud.com / root / /opt/tour-backend
# 가상환경이 켜져 있는지 확인한다
[root@backend ~]# which pip
  > /opt/tour-backend/venv/bin/pip
# 설치된 패키지와 버전을 requirements.txt 로 저장한다
[root@backend ~]# pip freeze > requirements.txt
# 저장된 패키지 개수를 확인한다
[root@backend ~]# wc -l < requirements.txt
<- 약 24개
# 지금까지 직접 설치한 핵심 패키지 5개가 모두 들어 있는지 확인한다
[root@backend ~]# grep -iE "^(fastapi|uvicorn|pymysql|pymongo|pydantic-settings)==" requirements.txt
# 전체 내용을 확인한다
[root@backend ~]# cat requirements.txt

9. 설정 모듈 작성
1) 모듈 작성 전 확인
# 작업 위치로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
# 작업 환경을 확인한다
[root@backend ~]# hostname; whoami; pwd
  > backendserver.cloud.com / root / /opt/tour-backend
# config 폴더 안의 파일을 확인한다
[root@backend ~]# ls -l config/
<- __init__.py, settings.py 두 개
# settings.py 가 아직 비어 있는지 확인한다
[root@backend ~]# wc -c < config/settings.py
<- 0 이 나오면 정상
# .env 가 있고 tourapp 소유인지 확인한다
[root@backend ~]# ls -l .env
<- -rw------- tourapp tourapp
# pydantic-settings 가 불러와지는지 확인한다
[root@backend ~]# python -c "from pydantic_settings import BaseSettings; print('OK')"
  > OK

2) config/settings.py 작성
# 작업 위치로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
# 작업 환경을 확인한다
[root@backend ~]# hostname; whoami; pwd
  > backendserver.cloud.com / root / /opt/tour-backend
# /opt/tour-backend/config/settings.py 를 작성한다
[root@backend ~]# cat > config/settings.py << 'EOF'
  > # .env 파일의 설정값을 읽고, 형식이 맞는지 검사하는 모듈
  > from functools import lru_cache
  > from pathlib import Path
  >
  > from pydantic import Field, SecretStr
  > from pydantic_settings import BaseSettings, SettingsConfigDict
  >
  > # 프로젝트 최상위 폴더 (/opt/tour-backend)
  > # 이 파일(config/settings.py)의 위치를 기준으로 계산하므로, 어디서 실행해도 같은 .env를 찾음
  > BASE_DIR = Path(__file__).resolve().parent.parent
  >
  >
  > class Settings(BaseSettings):
  >     # 설정을 읽어 올 위치와 방법
  >     model_config = SettingsConfigDict(
  >         env_file=BASE_DIR / ".env",   # 읽을 파일
  >         env_file_encoding="utf-8",    # 한글 주석이 있어도 읽을 수 있게
  >         extra="ignore",               # .env에 아래에 없는 항목이 있어도 오류 내지 않음
  >     )
  >
  >     # ===== DB1 : MariaDB =====
  >     # 변수 이름은 .env의 대문자 이름과 자동으로 연결됨 (MARIADB_HOST → mariadb_host)
  >     mariadb_host: str                                      # 필수: 없으면 시작 시 오류
  >     mariadb_port: int = Field(default=3306, ge=1, le=65535) # 숫자로 변환, 1~65535만 허
  용
  >     mariadb_user: str
  >     mariadb_password: SecretStr                            # 출력해도 ********** 로 가려
  짐
  >     mariadb_db: str
  >
  >     # ===== DB2 : MongoDB =====
  >     mongo_host: str
  >     mongo_port: int = Field(default=27017, ge=1, le=65535)
  >     mongo_user: str
  >     mongo_password: SecretStr
  >     mongo_db: str
  >     mongo_auth_source: str = "tourdb"               # 계정이 등록된 DB
  >
  >     # ===== 공통 =====
  >     # DB 연결을 기다리는 최대 시간(초). .env에 없으면 3초 사용
  >     db_timeout: int = Field(default=3, ge=1, le=30)
  >
  >
  > # 설정 객체를 한 번만 만들고 재사용 (요청마다 .env를 다시 읽지 않도록)
  > @lru_cache
  > def get_settings() -> Settings:
  >     return Settings()
<- 본문 다음 줄에 EOF 를 입력해 닫는다
<- 'EOF' 에 따옴표를 붙여 내용이 그대로 저장되게 한다
# 작성된 내용을 확인한다
[root@backend ~]# cat config/settings.py
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile config/settings.py
<- 출력이 없으면 정상
# 문법 확인 때 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf config/__pycache__

3) 설정값 불러오기 검증
# 작업 위치로 이동하고 가상환경을 켠다
[root@backend ~]# cd /opt/tour-backend && source venv/bin/activate
# 작업 환경을 확인한다
[root@backend ~]# hostname; whoami; pwd
  > backendserver.cloud.com / root / /opt/tour-backend
# [확인 1] 설정값을 불러와서 값과 형식을 출력한다
[root@backend ~]# python -c "
from config.settings import get_settings
s = get_settings()
print('MariaDB :', s.mariadb_host, s.mariadb_port, type(s.mariadb_port).__name__, s.mariadb_user, s.mariadb_db)print('MongoDB :', s.mongo_host, s.mongo_port, type(s.mongo_port).__name__, s.mongo_user,s.mongo_db, s.mongo_auth_source)print('timeout :', s.db_timeout)print('비밀번호 출력 :', s.mariadb_password, s.mongo_password)print('비밀번호 일치 :', s.mariadb_password.get_secret_value() == '직접 정한 비밀번호', s.mongo_password.get_secret_value() == '직접 정한 비밀번호')print('설정 재사용        :', get_settings() is s)
"
<- 「비밀번호 출력」 은 ********** 로 가려져 나온다
<- 「비밀번호 일치」 의 비교 값 자리에는 .env 에 넣은 비밀번호를 적는다
# [확인 2] 다른 폴더(/)에서 실행해도 같은 .env 를 찾는지 확인한다
[root@backend ~]# cd / && /opt/tour-backend/venv/bin/python -c "
import sys; sys.path.insert(0, '/opt/tour-backend')
from config.settings import get_settings, BASE_DIR
print('BASE_DIR :', BASE_DIR)
print('읽은 값 :', get_settings().mariadb_host)
"
<- 15장 · 166쪽 systemd 실행에 대비한 확인
# 프로젝트 폴더로 돌아온다
[root@backend ~]# cd /opt/tour-backend
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf config/__pycache__

10. DB 연결 모듈 작성
1) 공통 오류 정의 (db/__init__.py)
# db/__init__.py 가 비어 있는지 확인한다
[root@backend ~]# wc -c < db/__init__.py
<- 0 이 나오면 정상
# /opt/tour-backend/db/__init__.py 를 작성한다
[root@backend ~]# cat > db/__init__.py << 'EOF'
  > # db 패키지 공통 정의
  >
  >
  > class DBConnectionError(Exception):
  >     """DB(MariaDB 또는 MongoDB)에 연결하지 못했을 때 발생시키는 오류.
  >
  >     db/mariadb.py, db/mongodb.py가 각 드라이버의 오류를 이 오류로 바꿔서 내보낸다.
  >     14장에서 이 오류를 받으면 Frontend에 '503 서비스 일시 중단' 응답을 보낸다.
  >     """
<- 본문 다음 줄에 EOF 를 입력해 닫는다
# 작성된 내용을 확인한다
[root@backend ~]# cat db/__init__.py
# 불러와지는지 확인한다
[root@backend ~]# python -c "from db import DBConnectionError; print(DBConnectionError.__name__)"
  > DBConnectionError
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__

2) MariaDB 연결 모듈 작성 (db/mariadb.py)
- DB1(MariaDB) 연결과 조회를 맡는 모듈입니다.
- 9장 · 135쪽의 설정값으로 PyMySQL 연결을 만들고(utf8mb4, 결과는 딕셔너리, autocommit), 조회가끝나면 연결을 닫습니다.
- 접속 단계의 오류와 조회 중 연결이 끊긴 오류는 DBConnectionError 로 바꿔 내보내고, 그 밖의 오류(없는 테이블 · SQL 문법 등)는 그대로 올립니다.
- 본문이 60줄을 넘어 전문은 싣지 않습니다.
- QUERY_TIMEOUT = 10 : 조회 1건의 결과를 기다리는 최대 시간(초)
- _is_connection_problem(e) : 조회 중 오류가 연결 문제인지 판단 (InterfaceError, 오류 번호 2000번대 — 2003 · 2006 · 2013)
- get_connection : DB1 에 접속하고 사용이 끝나면 닫는 컨텍스트 매니저. 접속 대기는 db_timeout, 조회 대기는 QUERY_TIMEOUT
- _run(sql, params, one) : SQL 실행 공통 함수. 값은 params 로 따로 넘김 (SQL 주입 방지)
- fetch_all(sql, params=None) : 여러 건을 딕셔너리 목록으로. 없으면 빈 목록
- fetch_one(sql, params=None) : 1건을 딕셔너리로. 없으면 None
- ping : SELECT 1 이 되는지 확인 (/health 에서 사용)
# db/mariadb.py 가 비어 있는지 확인한다
[root@backend ~]# wc -c < db/mariadb.py
<- 0 이 나오면 정상
# /opt/tour-backend/db/mariadb.py 를 작성한다
[root@backend ~]# cat > db/mariadb.py << 'EOF'
<- 본문 다음 줄에 EOF 를 입력해 닫는다
# 작성된 내용을 확인한다
[root@backend ~]# cat db/mariadb.py
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile db/mariadb.py
<- 출력이 없으면 정상
# 문법 확인 때 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__

3) MongoDB 연결 모듈 작성 (db/mongodb.py)
- DB2(MongoDB) 연결과 조회를 맡는 모듈입니다.
- MongoClient 를 한 번만 만들어 재사용하고(연결 풀 공유), 연결 실패와 인증 실패(오류 코드 18)만DBConnectionError 로 바꿔 내보냅니다.
- 조회 결과의 _id(ObjectId)는 JSON 응답에서 오류가 나지 않도록 문자열로 바꿉니다.
- 본문이 60줄을 넘어 전문은 싣지 않습니다.
- QUERY_TIMEOUT = 10, AUTH_FAILED_CODE = 18 : 조회 대기 최대 시간(초), 인증 실패 오류 코드
- get_client : MongoClient 를 한 번만 만들고 재사용. authSource, 시간 제한, appname "tour-backend" 지정. 만들 때가 아니라 처음 조회할 때 접속
- get_db : .env 의 MONGO_DB(tourdb) 데이터베이스를 돌려줌
- _to_connection_error(e) : 연결 문제인 오류만 DBConnectionError 로 바꿈. 아니면 None
- _clean(doc) : _id 를 문자열로 변경
- find_many(collection, query, projection, sort, skip, limit) : 조건에 맞는 문서 여러 건.limit=0 이면 제한 없음
- find_one(collection, query, projection) : 문서 1건. 없으면 None
- count(collection, query) : 문서 개수 (페이지네이션의 전체 건수)
- ping : 접속과 인증까지 되는지 확인 (/health 에서 사용)
- close : 서버가 종료될 때 MongoClient 연결을 정리
# db/mongodb.py 가 비어 있는지 확인한다
[root@backend ~]# wc -c < db/mongodb.py
<- 0 이 나오면 정상
# /opt/tour-backend/db/mongodb.py 를 작성한다
[root@backend ~]# cat > db/mongodb.py << 'EOF'
<- 본문 다음 줄에 EOF 를 입력해 닫는다
# 작성된 내용을 확인한다
[root@backend ~]# cat db/mongodb.py
<- 마지막 줄이 get_client.cache_clear() 인지 확인한다
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile db/mongodb.py
<- 출력이 없으면 정상
# 문법 확인 때 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__

4) 연결 모듈 검증
# db/mongodb.py 에서 사용하지 않는 줄을 지운다
[root@backend ~]# sed -i '/^from typing import Any$/d' db/mongodb.py
# 지워졌는지 확인한다
[root@backend ~]# grep -n "from typing import Any" db/mongodb.py
<- 출력이 없으면 정상
# 지운 뒤에도 문법 오류가 없는지 확인한다
[root@backend ~]# python -m py_compile db/mongodb.py
<- 출력이 없으면 정상
# [확인 1] MariaDB 모듈: ping 결과와 걸린 시간, 조회 때 나오는 오류 종류를 확인한다
[root@backend ~]# python -c "
import time
from db import mariadb, DBConnectionError
t = time.monotonic()
print('MariaDB ping :', mariadb.ping(), f'({time.monotonic() - t:.1f}초)')
try:
     mariadb.fetch_all('SELECT 1')
except DBConnectionError as e:
     print('조회 시 오류 :', type(e).__name__, '→', e)
"
# [확인 2] MongoDB 모듈: ping 결과와 걸린 시간, 조회 때 나오는 오류 종류를 확인한다
[root@backend ~]# python -c "
import time
from db import mongodb, DBConnectionError
t = time.monotonic()
print('MongoDB ping :', mongodb.ping(), f'({time.monotonic() - t:.1f}초)')
try:
     mongodb.find_many('places', limit=1)
except DBConnectionError as e:
     print('조회 시 오류 :', type(e).__name__, '→', str(e)[:80])
mongodb.close()
"
# [확인 3] MongoDB 의 _id(ObjectId)가 문자열로 바뀌는지 확인한다
[root@backend ~]# python -c "
from bson import ObjectId
from db.mongodb import _clean
doc = _clean({'_id': ObjectId(), 'name': '테스트'})
print('_id 형식 :', type(doc['_id']).__name__, doc['_id'])
"
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__ config/__pycache__

5) 실제 연결 검증
- 10장 · 138쪽의 조회 함수로 실제 검색 조건을 실행해 봅니다.
- 먼저 DB2(MongoDB) 쪽입니다.
# 10장 · 138쪽의 조회 함수로 실제 검색 조건을 실행한다 (DB2)
[root@backend ~]# python -c "
from datetime import datetime
from db import mongodb
# ① 서울(sido_code '11') 관광지 개수 (DB2 문서 기준 770)
print('① 서울 관광지 수 :', mongodb.count('places', {'sido_code': '11'}))
# ② 종로구(11110) 관광지 3건 - 이름, 좌표, 분류만
rows = mongodb.find_many('places', {'sigungu_code': '11110'},
                         {'name': 1, 'lat': 1, 'lng': 1, 'category1': 1}, sort=[('name',
1)], limit=3)
for r in rows: print('② 관광지 :', r)
# ③ 2026-11-10 ~ 2026-11-15 기간과 하루라도 겹치는 축제 (시작일 <= 기간 끝, 종료일 >= 기간 시작)q = {'start_date': {'\$lte': datetime(2026, 11, 15)}, 'end_date': {'\$gte': datetime(2026, 11, 10)}}print('③ 겹치는 축제 수 :', mongodb.count('festivals', q))for r in mongodb.find_many('festivals', q, {'name': 1, 'sido': 1, 'start_date': 1, 'end_date': 1}, sort=[('start_date', 1)], limit=3):print('③ 축제 :', r)print('③ 날짜 형식 :', type(r['start_date']).__name__)
# ④ 혼잡도가 연결된 관광지 하나의 날짜별 집중률 3일치
c = mongodb.find_one('place_congestion', {'place_id': {'\$ne': None}}, {'place_id': 1})
pid = c['place_id']
print('④ 관광지 :', mongodb.find_one('places', {'_id': pid}, {'name': 1, 'sigungu': 1}))
for r in mongodb.find_many('place_congestion', {'place_id': pid}, {'date': 1, 'rate': 1, '_id': 0}, sort=[('date', 1)], limit=3):print('④ 혼잡도 :', r)
# ⑤ 없는 _id 조회 -> None 이어야 함 (상세 조회 404의 근거)
print('⑤ 없는 id :', mongodb.find_one('places', {'_id': 'no-such-id'}))
mongodb.close()
"
<- ① 은 DB2 문서 기준 770 이면 성공
<- ⑤ 는 None 이면 성공
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__ config/__pycache__
- 다음은 DB1(MariaDB) 쪽입니다.
- db/mariadb.py 의 함수 모양을 확인하고 실제로 조회합니다.
# 10장 · 138쪽 함수(db/mariadb.py)로 DB1 을 실제로 조회한다
[root@backend ~]# python - <<'EOF'
  > import inspect, time
  > from db import mariadb as m
  >
  > # ① 함수 모양과 연결
  > print("① fetch_all", inspect.signature(m.fetch_all), "| fetch_one", inspect.signature(m.fetch_one), "| ping", m.ping())
  >
  > # ② 4개 정제 테이블 행 수
  > for t in ("places", "festivals", "place_visitors", "festival_visitors"):
  >     print("②", t, m.fetch_one(f"SELECT COUNT(*) AS n FROM {t}")["n"])
  >
  > # ③ 광산구 관광지 2건: 값과 파이썬 형식 (좌표 Decimal, 코드 str)
  > t0 = time.perf_counter()
  > rows = m.fetch_all("SELECT place_id, name, sido_code, sigungu_code, name_key, lat, lng,parking "
  >                    "FROM places WHERE sigungu_code = %s ORDER BY name LIMIT 2", ("1233
  0",))
  > print(f"③ {(time.perf_counter()-t0)*1000:.0f}ms", rows)
  > print("   형식", {k: type(v).__name__ for k, v in rows[0].items()})
  >
  > # ④ 기간이 겹치는 광주 동구 축제: 날짜 형식 (date)
  > rows = m.fetch_all("SELECT festival_id, name, start_date, end_date FROM festivals "
  >                    "WHERE sigungu_code = %s AND start_date <= %s AND end_date >= %s ORDE
  R BY start_date LIMIT 3",
  >                    ("12210", "2026-11-13", "2026-11-11"))
  > print("④", rows)
  >
  > # ⑤ 경복궁(종로구) 2025년 11월 입장객: 혼잡도 last_year에 쓸 값
  > print("⑤", m.fetch_all("SELECT name, base_year, base_month, visitors, visitors_domestic,visitors_foreign "
  >                        "FROM place_visitors WHERE sigungu_code = %s AND name_key = %s AN
  D base_year = %s AND base_month = %s",
  >                        ("11110", "경복궁", 2025, 11)))
<- 본문 다음 줄에 EOF 를 입력해 닫는다. EOF 줄까지 한 번에 붙여 넣는다
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__ config/__pycache__
<- root 로 만든 캐시가 남지 않게 한다

11. 요청 및 응답 스키마 작성
- 검색 API 가 받는 조건(요청)과 돌려주는 모양(응답)을 schemas/search.py 한 파일에 정합니다.
- 혼잡도 단계 경계(40 / 70)도 이 파일에 있습니다.
- 작업 위치는 /opt/tour-backend, 가상환경이 켜진 상태입니다.
1) 검색 조건 및 응답 형식 확정
- 혼잡도 단계 경계를 정하기 전에 DB2 place_congestion 의 rate 분포를 봅니다.
# 오늘(2026-11-10) 이후 혼잡도(rate)의 분포를 본다: 건수, 최소, 최대, 백분위 값
[root@backend ~]# python -c "
from datetime import datetime
from db import mongodb
r = list(mongodb.get_db()['place_congestion'].aggregate([
    {'\$match': {'date': {'\$gte': datetime(2026, 11, 10)}}},
    {'\$group': {'_id': None, 'n': {'\$sum': 1}, 'min': {'\$min': '\$rate'}, 'max': {'\$ma
x': '\$rate'},
                 'p': {'\$percentile': {'input': '\$rate', 'p': [0.25, 0.33, 0.5, 0.66, 0.7
5], 'method': 'approximate'}}}}
]))[0]
print('건수 :', r['n'], '/ 최소 :', r['min'], '/ 최대 :', r['max'])
print('백분위 25·33·50·66·75% :', [round(x, 2) for x in r['p']])
mongodb.close()
"
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf db/__pycache__ config/__pycache__

2) schemas/search.py 작성
- schemas/search.py 는 약 180줄이라 전문 대신 구성을 적습니다.
- 하는 일: 검색 API 의 요청(검색 조건 9개)과 응답 형식을 pydantic 모델로 정의합니다. 기준 문서는「검색 API 규격 + Backend 할 일」 v2 (2026-11-10).
- 조건에 없는 이름(예: time, sido)이 오거나 허용 값 밖이면 422 로 거절됩니다.
- 혼잡도 단계 기준(팀 확정): 40 미만 한산(low) / 40 이상 70 미만 보통(medium) / 70 이상 혼잡(high).
이름                     한 줄 풀이
MAX_RANGE_DAYS = 365   검색 기간의 최대 길이(일)
CONGESTION_MEDIUM_FR   혼잡도 단계 경계
OM = 40.0, CONGESTIO
N_HIGH_FROM = 70.0
LONG_TERM_DAYS = 60    축제 기간이 이 일수를 넘으면 긴 기간 축제(long_term)
Category / ItemCateg   검색 조건 all · place · festival / 결과 1건의 종류 place · festival
ory
CongestionFilter       any(상관없음) · low(한산만) · medium(보통까지)
CongestionLevel / Co   low · medium · high / forecast · last_year · past_year
ngestionBasis
Source                 db1 · db2
congestion_level(rat   집중률 · 이용객 비율(0~100)을 단계로 변경
e)
이름                     한 줄 풀이
SearchParams           요청 9개: start_date, end_date, sido_code(숫자 2자리 또는 5자리), sigungu_code
                       (숫자 5자리), category(기본 all), congestion(기본 any), keyword(최대 50자), pag
                       e(기본 1, 1 이상), size(기본 20, 1~50). 정의하지 않은 이름은 거절(extra forbid)
SearchParams.empty_t   앞뒤 공백을 지우고 빈 값은 「입력하지 않음」으로
o_none
SearchParams.check_r   날짜가 하나만 오면 그 하루로 · end_date 가 start_date 보다 빠르면 거절 · 기간 365
ules                   일 초과 거절 · 시군구 코드 앞 2자리가 시도 코드와 다르면 거절
Congestion             혼잡도 객체: level, basis, rate(forecast 일 때 기간 평균), visitors · base_year
                       · base_month(last_year · past_year 일 때). 정보가 없어도 객체로 보내고 값만 null
SearchItem             결과 1건(필드 20개): id, source, category, name, sido, sigungu, sido_code, sig
                       ungu_code, road_address, lat, lng, image, image_license, description, homepag
                       e, start_date, end_date, long_term, previous_visitors, congestion
SearchResponse         page, size, total, congestion_applied_to(항상 place), items
Facilities             DB1 관광지 시설정보: amenities, culture, leisure, lodging, dining, parking
CongestionDay          날짜별 혼잡도 예측 1건: date, rate, level
PlaceDetail            SearchItem + jibun_address, manager, manager_tel, place, facilities, congesti
                       on_forecast(오늘부터 최대 30일)
ErrorResponse          오류 응답(404, 503 등): detail

# 위치를 확인한다
[root@backend ~]# cd /opt/tour-backend && pwd
  > /opt/tour-backend
# 수정 전 파일을 백업한다 (지금은 빈 파일)
[root@backend ~]# cp -p schemas/search.py /root/backup/search.py.before-11-2
# schemas/search.py 를 작성한다 (규격 v2)
[root@backend ~]# cat > schemas/search.py << 'EOF'
<- 본문은 위 표의 구성
# 파일이 정확히 저장됐는지 md5 로 확인한다
[root@backend ~]# md5sum schemas/search.py
<- 25a577f1402aa4fe05adef536b5f54fc 이어야 함
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile schemas/search.py
<- 출력이 없으면 정상
# 불러와지는지 확인한다
[root@backend ~]# python -c "from schemas.search import SearchParams, SearchResponse, PlaceDetail; print('OK')"
  > OK
# 코드를 바꿨으므로 캐시를 지우고 소유자를 맞춘다
[root@backend ~]# rm -rf schemas/__pycache__
[root@backend ~]# chown -R tourapp:tourapp /opt/tour-backend
<- 아직 어느 주소에도 연결하지 않은 파일이라 API 재시작은 13-4 에서 함께 한다

3) 스키마 검증
# ① ~ ④ 스키마 규칙을 확인한다
[root@backend ~]# python -c "
from schemas.search import *
# ① 정상 입력: end_date 없음 → 그 하루, keyword 공백 제거, 빈 sido_code → 미입력
p = SearchParams(start_date='2026-11-14', sido_code=' ', sigungu_code='11110', keyword=' 한옥 ', congestion='medium')print('①', p.start_date, p.end_date, repr(p.sido_code), repr(p.keyword), p.category, p.page,p.size)
# ② 잘못된 입력은 모두 거절되어야 함
bad = [dict(time='10'), dict(start_date='2026-11-16', end_date='2026-11-14'), dict(start_date='2026-01-01', end_date='2027-06-01'),dict(sido_code='11', sigungu_code='41430'), dict(sido_code='1'), dict(size=51), dict(congestion='high')]for b in bad:try:SearchParams(**b); print('② 통과됨(문제)', b)except Exception as e:print('② 거절', list(b), '→', e.errors()[0]['type'])
# ③ 혼잡도 단계 경계값
print('③', [(x, congestion_level(x)) for x in (39.99, 40, 69.99, 70)])
# ④ 축제 1건 응답 JSON (필드 순서, congestion은 값이 모두 null인 객체)
it = SearchItem(id='db2-1', source='db2', category='festival', name='축제', start_date='2026-11-14', end_date='2026-11-16')print('④', SearchResponse(page=1, size=20, total=1, items=[it]).model_dump_json())"
<- ① end_date 가 start_date 와 같은 날, sido_code 는 None, keyword 는 '한옥'
<- ② 7건 모두 「거절」로 나와야 함 (「통과됨(문제)」가 있으면 안 됨)
<- ③ 39.99 low / 40 medium / 69.99 medium / 70 high
<- ④ congestion 은 값이 모두 null 인 객체
# ⑤ FastAPI 가 SearchParams 를 주소 매개변수(?이름=값) 9개로 인식하는지 확인한다 (서버는 띄우지않음)
[root@backend ~]# python -c "
from typing import Annotated
from fastapi import FastAPI, Query
from schemas.search import SearchParams, SearchResponse
app = FastAPI()
@app.get('/api/search', response_model=SearchResponse)
def search(params: Annotated[SearchParams, Query()]): ...
ps = app.openapi()['paths']['/api/search']['get']['parameters']
print('⑤', len(ps), [p['name'] for p in ps])
"
<- 9 와 매개변수 이름 9개가 나오면 성공
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf schemas/__pycache__

4) 이용객 기반 혼잡도 분포 확인
- 예측이 없는 관광지는 DB1 이용객으로 혼잡도를 냅니다.
- 이용객 비율 = 그 달 이용객 ÷ 그 관광지의 가장 많은 달 × 100.
- 이 비율에 같은 40 / 70 기준을 써도 되는지 분포로 확인합니다.
# 이용객 비율의 분포를 DB1 에서 조회한다
[root@backend ~]# mariadb -h 10.10.56.102 -u tour_reader -p tourdb --table -e "
-- ① 전체 달: 40/70 기준으로 나눈 비율과 평균
SELECT COUNT(*) n,
       ROUND(100*AVG(r<40),1) low_pct, ROUND(100*AVG(r>=40 AND r<70),1) medium_pct, ROUND(10
0*AVG(r>=70),1) high_pct,
       ROUND(AVG(r),1) avg_rate
  FROM (SELECT 100*visitors/NULLIF(MAX(visitors) OVER (PARTITION BY sigungu_code, name_key),
0) r
          FROM place_visitors) x WHERE r IS NOT NULL;
-- ② 발표 때 검색할 달(작년 11월)만
SELECT COUNT(*) n,
       ROUND(100*AVG(r<40),1) low_pct, ROUND(100*AVG(r>=40 AND r<70),1) medium_pct, ROUND(10
0*AVG(r>=70),1) high_pct,
       ROUND(AVG(r),1) avg_rate
  FROM (SELECT base_year, base_month,
               100*visitors/NULLIF(MAX(visitors) OVER (PARTITION BY sigungu_code, name_key),
0) r
          FROM place_visitors) x WHERE r IS NOT NULL AND base_year=2025 AND base_month=11;
-- ③ 10 단위 구간별 행 수 (어느 쪽으로 몰리는지)
SELECT FLOOR(LEAST(r,99.99)/10)*10 AS from_rate, COUNT(*) n
  FROM (SELECT 100*visitors/NULLIF(MAX(visitors) OVER (PARTITION BY sigungu_code, name_key),
0) r
          FROM place_visitors) x WHERE r IS NOT NULL GROUP BY 1 ORDER BY 1;
-- ④ 예: 경복궁 2025년 월별 비율
SELECT base_month, visitors,
       ROUND(100*visitors/MAX(visitors) OVER (),1) rate
  FROM place_visitors WHERE sigungu_code='11110' AND name_key='경복궁' AND base_year=2025 ORDER BY base_month;"
<- 비밀번호를 물으면 tour_reader 의 직접 정한 비밀번호를 입력한다

5) 세종시 수정
- 원인: 세종은 데이터(DB1 · DB2)에 시도 코드가 36110(5자리)으로 들어 있는데, 화면은 2자리 36 으로보냅니다.
- 조치: schemas/search.py 를 v2.2 로 다시 작성했습니다. 11-2 판에서 달라진 곳은 아래 넷입니다.
- 상수 SEJONG_CODE = "36110" 추가 (세종은 시군구 없이 시도 = 시군구 코드).
- SearchParams.sejong_code 검증 함수 추가: sido_code 가 36 이면 36110 으로 변경.
- sido_code 설명을 「36 또는 36110 세종」으로 고침.
- SearchItem.id 설명을 「db2-contentid / db1-p번호(관광지) / db1-f번호(축제)」로 고침.
- 확인: 36 과 36110 이 같은 건수로 나오고, 다른 시도는 그대로입니다.
# 변경 전 파일을 백업한다
[root@backend ~]# cp -p schemas/search.py /root/backup/schemas-search.py.before-11-5
# 파일 전체를 다시 작성한다 (EOF 줄까지 한 번에 붙여 넣기)
[root@backend ~]# cat > schemas/search.py <<'EOF'
<- 본문은 11-2 판 + 위 네 곳
# 파일이 정확히 들어갔는지 확인한다 (md5, 줄 수, 문법)
[root@backend ~]# md5sum schemas/search.py; wc -l schemas/search.py
[root@backend ~]# python -m py_compile schemas/search.py
<- 문법 확인은 출력이 없으면 정상.
# 변환을 확인한다: 36 · ' 36 ' · 36110 → 36110, 다른 시도는 그대로, 세종 + 다른 시군구는 거절
[root@backend ~]# python -c "
from schemas.search import SearchParams as P
print('①', P(sido_code='36').sido_code, P(sido_code=' 36 ').sido_code, P(sido_code='36110').sido_code, P(sido_code='11').sido_code)try: P(sido_code='36', sigungu_code='11110'); print('② 통과됨(문제)')except Exception as e: print('② 거절', e.errors()[0]['type'])"
<- ① 36110 36110 36110 11 / ② 거절 이면 성공
# 코드 변경 후 처리: 캐시 정리 → 소유자 → 서비스 재시작 → 상태 확인
[root@backend ~]# rm -rf schemas/__pycache__
[root@backend ~]# chown -R tourapp:tourapp /opt/tour-backend
[root@backend ~]# systemctl restart tour-backend
[root@backend ~]# sleep 2; systemctl is-active tour-backend; curl -s http://127.0.0.1:8000/health; echo
<- active 와 /health 응답 JSON 이 나오면 성공
# ③ API 로 확인한다: 세종 36 / 36110 이 같은 건수, 10월 축제에 세종한글축제, 다른 시도는 그대로
[root@backend ~]# for q in 'sido_code=36' 'sido_code=36110' 'sido_code=36&start_date=2026-10-01&end_date=2026-10-31&category=festival' 'sido_code=11'; docurl -s "http://127.0.0.1:8000/api/search?$q&size=5" | python -c "import json, sys; d = json.load(sys.stdin)print('③ $q', '→ total', d['total'], [i['name'] for i in d['items'] if i['category'] == 'festival'][:3])"done
<- sido_code=36 과 36110 의 total 이 같아야 함. 10월 축제 목록에 세종한글축제가 보여야 함

12. 검색 서비스 작성
- services/search.py 는 검색 조건을 받아 DB2(MongoDB)와 DB1(MariaDB)을 조회하고, 같은 장소를 하나로 합쳐 응답 모양으로 돌려주는 파일입니다.
- 두 번에 걸쳐 썼습니다 — 12-2 에서 DB2 만 조회하는 판(v2.1)을 쓰고, DB1 정제가 끝난 뒤 12-4 에서DB1 을 합치는 판(v2.2)으로 다시 썼습니다.
1) DB2 실제 필드 이름 및 형식 확인
# ① 컬렉션마다 첫 문서 1건을 본다: 필드 이름, 파이썬 형식, 값 앞부분
[root@backend ~]# python -c "
from db.mongodb import get_db
db = get_db()
for c in ('places', 'festivals', 'place_congestion'):
    d = db[c].find_one({}, sort=[('_id', 1)])
    print('①', c, db[c].estimated_document_count(), '건')
    for k, v in d.items():
        print('    ', k, type(v).__name__, repr(v)[:45])
"
# ② ~ ⑤ 코드에 쓸 값을 점검한다
[root@backend ~]# python -c "
from db.mongodb import get_db
db = get_db()
pc = db.place_congestion
# ② 혼잡도 예측 날짜 범위, place_id가 연결된 행 수
print('②', pc.find_one(sort=[('date', 1)])['date'], '~', pc.find_one(sort=[('date', -1)])['date'], '| 연결된 행', pc.count_documents({'place_id': {'\$ne': None}}))
# ③ 이미지 주소가 http:// / https:// 인 건수
for c in ('places', 'festivals'):
    print('③', c, 'http', db[c].count_documents({'image': {'\$regex': '^http://'}}), '/ https', db[c].count_documents({'image': {'\$regex': '^https://'}}))
# ④ 기간이 60일을 넘는 축제 수 (long_term 후보)
r = list(db.festivals.aggregate([{'\$match': {'\$expr': {'\$gt': [{'\$dateDiff': {'startDate': '\$start_date', 'endDate': '\$end_date', 'unit': 'day'}}, 60]}}}, {'\$count': 'n'}]))print('④ 60일 넘는 축제', r[0]['n'] if r else 0)
# ⑤ 텍스트 인덱스 이름
print('⑤', [i['name'] for i in db.places.list_indexes() if 'text' in i['name']], [i['name']for i in db.festivals.list_indexes() if 'text' in i['name']])"
<- ④ 60일 넘는 축제는 55 (12-3 ⑥ 주석에 「12-1 ④의 55」로 적혀 있음)
# 공통 오류 클래스와 MongoDB 연결 함수 전체를 읽는다 (읽기만)
[root@backend ~]# cat db/__init__.py db/mongodb.py
# http 이미지 주소의 서버(호스트)별 건수를 본다
[root@backend ~]# python -c "
from db.mongodb import get_db
db = get_db()
for c in ('places', 'festivals'):
     r = db[c].aggregate([{'\$match': {'image': {'\$regex': '^http://'}}},
         {'\$group': {'_id': {'\$arrayElemAt': [{'\$split': ['\$image', '/']}, 2]}, 'n':
{'\$sum': 1}}}])
     print('②', c, [(x['_id'], x['n']) for x in r])
print('② 예시', db.places.find_one({'image': {'\$regex': '^http://'}}, {'image': 1})['imag
e'])
"
<- http 이미지는 모두 tong.visitkorea.or.kr 이고 https 를 지원한다 (12-2 코드 주석). 그래서 응답에서 http:// 를 https:// 로 바꾼다
- 2) services/search.py 작성 (DB2 만 조회하는 판, 규격 v2.1)
- 약 270줄이라 전문 대신 구성을 적습니다.
- 이 판은 12-4 에서 통째로 바뀌므로, 발표 때 설명할 흐름은 4) DB1 합치기의 단계 목록을 보면 됩니다.
- 하는 일: 검색 조건(SearchParams)으로 DB2 를 조회해 규격서 3-A(검색) · 3-B(상세) 모양으로 돌려줍니다. DB1 은 아직 조회하지 않습니다.
- 축제를 먼저, 관광지를 그다음에 놓고, 전체를 정렬한 뒤 페이지만큼 잘라 그 페이지의 문서만 전체 필드로 다시 읽습니다.
- 관광지 혼잡도는 DB2 place_congestion 예측의 기간 평균만 씁니다(basis = forecast). 지난 날짜는예측을 쓰지 않아 단계가 null 입니다.
- 날짜 조건이 없으면 축제는 오늘(서울 시간) 기준으로 아직 끝나지 않은 것만 냅니다(규격 v2.1).
- 상세(get_place_detail)는 db2-… id 만 받고, db1-… 은 None(404)입니다.
함수                한 줄 풀이
_today / _dt / _ 서울 시간 오늘 날짜 / 날짜 → DB2 형식(0시 datetime) / DB2 datetime → 날짜
to_date
_https            이미지 주소 http:// → https://
_long_term        축제 기간이 60일을 넘으면 True
_aggregate        aggregate 실행. 연결 오류는 DBConnectionError(→ 503)로 변경
_region_filter    지역 조건. 시군구가 있으면 시군구만, 없으면 시도
_keyword_filter   이름 부분 일치 + 소개 글 단어 검색($text). $text 로 맞는 _id 를 먼저 구한 뒤 「이름 부
                  분 일치 또는 그 _id」로 묶음
_search_period    혼잡도 계산 기간. 날짜 조건이 없으면 오늘 하루
_forecast_avg     기간 중 오늘 이후 날의 평균 집중률을 place_id 별로
_congestion       평균 집중률을 소수 첫째 자리로 반올림 → 단계 → 혼잡도 객체
_item_fields      DB2 문서 → 결과 1건의 공통 필드(id 는 db2-_id)
_festival_keys    조건에 맞는 축제의 정렬 키: 짧은 축제 → 긴 축제, 각각 시작일 순 → 이름순
_place_keys       조건에 맞는 관광지의 정렬 키: 한산 → 보통 → 혼잡 → 정보 없음 → 이름순. 혼잡도 조건이 있
                  으면 단계가 안 맞거나 없는 관광지는 제외
search            축제 키 + 관광지 키 → 페이지만큼 자름 → 그 문서만 읽어 응답
get_place_detail 상세. 관광지는 오늘부터 최대 30일 날짜별 예측을 붙임

# services 폴더를 확인한다
[root@backend ~]# ls services/
<- __init__.py 가 있어야 함
# 변경 전 파일을 백업한다
[root@backend ~]# cp -p services/search.py /root/backup/services-search.py.before-12-2-v21
# 파일 전체를 다시 작성한다 (EOF 줄까지 한 번에 붙여 넣기)
[root@backend ~]# cat > services/search.py <<'EOF'
<- 본문은 위 표의 구성
# 파일이 정확히 들어갔는지 확인한다 (md5, 줄 수, 문법)
[root@backend ~]# md5sum services/search.py; wc -l services/search.py
[root@backend ~]# python -m py_compile services/search.py
<- 문법 확인은 출력이 없으면 정상
# 12-3 ② 를 다시 본다: 날짜 없이 서울 → 축제가 모두 오늘 이후에 끝나는지
[root@backend ~]# python - <<'EOF'
from schemas.search import SearchParams as P
import services.search as s
r = s.search(P(sido_code="11", category="festival", size=50))
print("② 서울 축제", r.total, "| 끝난 축제 없음:", all(i.end_date >= s._today() for i in r.items))for i in r.items[:5]:print("  ", i.id, i.name, i.start_date, "~", i.end_date, i.long_term)print("② 서울 전체", s.search(P(sido_code="11", size=1)).total)print("④ 기간 검색(그대로여야 함)", s.search(P(sigungu_code="11110", start_date="2026-11-14",end_date="2026-11-16", size=1)).total)
EOF
```

> 「끝난 축제 없음: True」이면 성공. 기간 검색 건수는 고치기 전과 같아야 함

```bash
# 코드 변경 후 처리: 소유자 → 서비스 재시작 → 상태 확인
[root@backend ~]# chown -R tourapp:tourapp /opt/tour-backend
[root@backend ~]# systemctl restart tour-backend
[root@backend ~]# sleep 2; systemctl is-active tour-backend; curl -s http://127.0.0.1:8000/health; echo
```

> active 와 /health 응답 JSON 이 나오면 성공

- 3) 서비스 검증 (조건 → 쿼리, 기간 평균 혼잡도, 정렬, 페이지, 상세 조회)

```bash
# 12-3 검증 스크립트를 실행한다 (EOF 줄까지 한 번에 붙여 넣기, 파일로 저장하지 않음)
[root@backend ~]# python - <<'EOF'
import time
from schemas.search import SearchParams as P
import services.search as s
def run(tag, **kw):
    t = time.perf_counter()
    r = s.search(P(**kw))
    ms = (time.perf_counter() - t) * 1000
    lv = {}
    for i in r.items:
        lv[i.congestion.level] = lv.get(i.congestion.level, 0) + 1
    print(f"{tag} total={r.total} items={len(r.items)} {ms:.0f}ms 단계={lv}")
    return r
# ① 조건 없음: 축제 전체 + 관광지 전체
run("①", size=1)
# ② 서울 전체(오늘): 앞 5건 (축제 먼저 → 관광지)
r = run("②", sido_code="11", size=50)
for i in r.items[:5]:
    print("   ", i.id, i.category, i.name, i.start_date, i.long_term, i.congestion.level, i.
congestion.rate)
cats = [i.category for i in r.items]
print("    축제가 모두 관광지보다 앞:", cats == sorted(cats, key=lambda c: c != "festival"))
# ③ 혼잡도 조건: 서울 관광지 low / medium (정보 없는 관광지 제외)
low = run("③ low", sido_code="11", category="place", congestion="low", size=50)
med = run("③ medium", sido_code="11", category="place", congestion="medium", size=50)
print("    low 결과가 모두 low:", all(i.congestion.level == "low" for i in low.items),
       "| medium 결과에 high·null 없음:", all(i.congestion.level in ("low", "medium") for i in
med.items))
# ④ 기간 3일 + 시군구(종로구): 축제 기간 겹침, 관광지 기간 평균
r = run("④", sigungu_code="11110", start_date="2026-11-14", end_date="2026-11-16", size=50)for i in r.items[:3]:print("   ", i.id, i.category, i.name, i.start_date, i.end_date, i.congestion.rate)
# ⑤ 키워드: 이름 부분 일치 + 소개 글 단어
run("⑤ 한옥", keyword="한옥", size=50)
# ⑥ 긴 축제 수 (12-1 ④의 55와 같아야 함)
keys = s._festival_keys(P(category="festival"), {})
print("⑥ 축제", len(keys), "긴 축제", sum(1 for k in keys if k["sort"][0]))
# ⑦ 지난 날짜: 예측을 쓰지 않으므로 단계가 모두 null
run("⑦ 지난 날짜", sido_code="11", category="place", start_date="2025-11-14", size=50)
# ⑧ 가장 무거운 조건: 전국 30일 + medium
run("⑧ 전국 30일 medium", start_date="2026-11-10", end_date="2026-12-09", congestion="medium", size=20)
# ⑨ 상세: 혼잡도 있는 관광지 / http 이미지 관광지 / 축제 / 없는 id
pid = s.get_db().place_congestion.find_one({"place_id": {"$ne": None}})["place_id"]
d = s.get_place_detail(f"db2-{pid}")
print("⑨ 관광지", d.id, d.name, d.congestion.level, d.congestion.rate, "예측", len(d.congestion_forecast), d.congestion_forecast[0].date, "~", d.congestion_forecast[-1].date)hid = s.get_db().places.find_one({"image": {"$regex": "^http://"}}, {"_id": 1})["_id"]print("⑨ 이미지", s.get_place_detail(f"db2-{hid}").image[:30])f = s.get_place_detail("db2-1004281")print("⑨ 축제", f.category, f.name, f.start_date, f.place, f.manager_tel, f.congestion_forecast)print("⑨ 없는 id", s.get_place_detail("db2-0"), s.get_place_detail("db1-1"))
EOF
```

> ② 「축제가 모두 관광지보다 앞: True」

> ③ 「low 결과가 모두 low: True | medium 결과에 high·null 없음: True」

> ④ 종로구 11-14~16 은 total 153 (12-5 ① 주석에 적힌 값), ⑤ 한옥은 36건 (12-5 ⑤ 주석에 적힌 값)

> ⑥ 긴 축제 55 (12-1 ④ 와 같아야 함)

> ⑦ 단계가 모두 null (지난 날짜는 예측을 쓰지 않음)

> ⑨ 이미지 주소는 https:// 로 시작, 없는 id 는 None None

- 4) DB1 합치기 (최종판, 규격 v2.2)
- services/search.py 를 통째로 다시 썼습니다.
- 약 550줄이라 전문 대신 흐름과 함수 목록을 적습니다.
- 하는 일: 검색 조건으로 DB2(MongoDB: places, festivals, place_congestion)와 DB1(MariaDB:places, festivals, place_visitors, festival_visitors)을 조회합니다.
- 같은 장소는 sigungu_code + name_key 로 찾아 하나로 합칩니다(축제는 여기에 시작 연도까지 같아야함).
- 합칠 때는 DB2 가 우선이고, DB1 은 빈 값 보충 · 시설정보 · 이용객에 씁니다.
- DB2 에 없고 DB1 에만 있는 장소도 결과에 나옵니다(id 는 db1-p번호 / db1-f번호).
- 요청 하나가 처리되는 순서 — GET /api/search (search 함수)
- 1. 지역 조건을 만듭니다. sigungu_code 가 있으면 시군구만, 없으면 sido_code, 둘 다 없으면 조건없음.
- 2. 축제 목록을 만듭니다 (category 가 all 또는 festival 일 때, _festival_keys).
- 1. 기간 조건: 날짜가 있으면 기간 겹침(축제 시작일 <= 검색 끝, 축제 종료일 >= 검색 시작). 날짜가 없으면 종료일 >= 오늘(서울 시간) — 아직 끝나지 않은 축제.- 2. DB2 festivals 에서 지역 · 기간에 맞는 축제를 전부 읽습니다(합치기용). 키워드가 있으면 그중키워드에 맞는 것의 _id 를 따로 구합니다(이름 부분 일치 또는 소개 글 $text 검색).- 3. DB1 festivals 에서 지역 · 기간 · 키워드(이름 또는 소개 글 LIKE 부분 일치)에 맞는 행을 읽습니다.- 4. 짝짓기(_match_db1): 키 = (sigungu_code, name_key, 시작 연도). DB1 행마다 키가 같은 DB2문서를 찾아 붙입니다. 키가 같은 DB2 문서가 여럿이면 이름이 글자 그대로 같은 것 → _id 가 작은것 하나에만 붙입니다. 짝이 없거나 name_key 가 없는 DB1 행은 「DB1 에만 있는 행」으로 남깁니다.- 5. 목록 = DB2 문서 중 키워드에 맞거나 DB1 짝이 붙은 것(DB1 쪽이 키워드에 맞아도 DB2 장소로 보여 줌) + DB1 에만 있는 행.- 6. 정렬: 짧은 축제 → 긴 축제(60일 초과), 각각 시작일 순 → 이름순.

- 3. 관광지 목록을 만듭니다 (category 가 all 또는 place 일 때, _place_keys).
- 1. DB2 places 에서 지역 안의 관광지를 전부 읽고, 키워드에 맞는 _id 를 구합니다.

- 2. DB1 places 에서 지역 · 키워드에 맞는 행을 읽습니다.

- 3. 짝짓기: 키 = (sigungu_code, name_key). 방법은 축제와 같습니다.

- 4. 혼잡도 재료를 읽습니다. 계산 기간은 검색 날짜(없으면 오늘 하루). DB2 place_congestion 에서 기간 중 오늘 이후 날의 평균 rate 를 place_id 별로, DB1 place_visitors 에서 기준 달의 연도별 이용객과 관광지별 「가장 많은 달 이용객」을 읽습니다.- 5. 후보마다 혼잡도를 정합니다: 예측(DB2) → 없으면 이용객(DB1). 아래 「혼잡도 계산 기준」 표.- 6. congestion 조건이 low 면 low 만, medium 이면 low · medium 만 남깁니다. 단계가 없는 관광지도 빠집니다. any 면 모두 남깁니다.- 7. 정렬: 한산 → 보통 → 혼잡 → 정보 없음, 각각 이름순.

- 4. 축제 목록 뒤에 관광지 목록을 이어 붙입니다. total = 이 전체 건수. 여기서 page · size 만큼 잘라냅니다.
- 5. 이번 페이지의 DB2 문서만 목록용 필드로 다시 읽습니다. DB1 행은 2 · 3단계에서 이미 읽었습니다.
- 6. 결과 1건씩 만듭니다. DB2 항목은 DB2 값으로 채우고, 비어 있는 road_address · lat · lng ·description · homepage 만 짝이 된 DB1 행 값으로 보충합니다(source = db2, id = db2-contentid). DB1 에만 있는 항목은 DB1 행으로 만듭니다(source = db1, id = db1-p번호 / db1-f번호, 이미지 없음).
- 7. 축제에는 전년 방문객을 채웁니다(_previous_visitors). DB1 festival_visitors 에서 name_key가 같고, 같은 시군구(또는 같은 시의 시 코드, 시군구가 비어 있는 광역 축제는 같은 시도)이며,plan_year 가 개최 연도 이하인 계획 중 가장 최근 것의 visitors 를 넣습니다.
- 8. SearchResponse(page, size, total, items) 로 돌려줍니다.
- 혼잡도 계산 기준 (관광지에만 적용.
- 단계는 40 미만 low / 40 이상 70 미만 medium / 70 이상 high)

```text
basis   언제                        계산                           응답에 담기는 값
forec   DB2 항목이고, 기간 중 오늘 이후 날에   그 날들의 평균 집중률을 소수 첫째 자        level, rate
ast     예측이 있을 때                  리로 반올림한 값
last_   예측이 없고(또는 DB1 에만 있는 관광    작년 같은 달 이용객(없으면 가장 최근        level, visitors, ba
year    지), 기간이 아직 다 지나지 않았을 때    해) ÷ 그 관광지의 가장 많은 달 × 100    se_year, base_month
past_   예측이 없고, 기간이 다 지났을 때       그 해 그 달 실제 이용객 ÷ 그 관광지의      level, visitors, ba
year                              가장 많은 달 × 100                se_year, base_month
(nul    예측도 이용객도 없을 때             —                            값이 모두 null 인 객
l)                                                             체
```

- 이용객은 (시군구 코드, name_key) 로 찾고, 없으면 같은 시의 시 코드(시군구 코드 앞 4자리 + 0,예: 41135 → 41130)로 한 번 더 찾습니다.
- 상세 — GET /api/places/{id} (get_place_detail 함수)
- 1. id 가 db2- 로 시작하면 DB2 places → festivals 순으로 문서를 찾고, 같은 장소의 DB1 행을sigungu_code(또는 시 코드) + name_key 로 찾습니다(축제는 시작 연도도 같아야 함, 이름이 같은 행우선).
- 2. id 가 db1-p번호 / db1-f번호 면 DB1 places / festivals 에서 그 번호의 행을 읽습니다. 그 밖의형식이거나 못 찾으면 None(라우트에서 404).
- 3. 관광지: DB2 항목이면 오늘부터 최대 30일의 날짜별 예측을 붙이고, 오늘 예측이 있으면 그 값으로혼잡도를 정합니다. 예측이 없으면 작년 같은 달 이용객(DB1)으로 정합니다.
- 4. 축제: 전년 방문객을 채웁니다.
- 5. 상세 필드: jibun_address 는 DB1 먼저, manager · manager_tel · place 는 DB2 먼저,facilities 는 관광지의 DB1 시설정보(없으면 null).
- 함수 목록 (12-2 판에서 새로 생기거나 바뀐 것)

```text
함수 · 상수                                  한 줄 풀이
DB1_PLACE_COLS / DB1_FESTIVAL_COLS       DB1 정제 테이블에서 읽는 열 목록
FILL_FIELDS                              DB2 값이 비었을 때 DB1 로 채우는 필드: road_address, la
                                         t, lng, description, homepage
_float                                   DB1 좌표(Decimal) → float
_city_code                               구 코드 → 같은 시의 시 코드 (41135 → 41130)
_like                                    LIKE 부분 일치 값. % · _ 는 글자 그대로 찾도록 ! 로 감쌌
_db1_region / _db1_visitor_region        DB1 지역 조건 / 입장객 지역 조건(시 코드로 남은 입장객도
                                         같이 찾음)
_db1_keyword                             DB1 키워드 조건: 이름 · 소개 글 모두 LIKE 부분 일치 (FULL
                                         TEXT 는 3글자 미만을 못 찾음)
_festival_date_filter                    축제 기간 조건을 DB2 용 · DB1 용으로 같이 만듦
_forecast_congestion                     평균 집중률 → 혼잡도 객체 (12-2 의 _congestion)
_visitor_ref                             이용객 기준 날짜와 「기간이 다 지났는지」
_visitor_maps                            DB1 입장객: 관광지별 연도별 그 달 이용객, 관광지별 가장 많
                                         은 달 이용객
_visitor_congestion                      이용객 기반 혼잡도 (11-4 의 비율, 같은 40 / 70 기준)
_db2_fields / _db1_fields                DB2 문서 / DB1 행 → 결과 1건의 공통 필드
_fill                                    합친 장소의 빈 값을 DB1 로 보충
_facilities                              DB1 관광지 시설정보
_previous_visitors                       축제 전년 방문객(DB1 개최계획)을 채움
_match_db1                               DB2 문서와 DB1 행을 같은 키로 짝지음
_festival_keys / _place_keys / search    위 단계 2 / 3 / 1·4~8
_db1_row / _detail_from_db2 / _detail_from_ 상세 조회
db1 / get_place_detail
```

```bash
# 변경 전 파일을 백업한다 (v2.1 판)
[root@backend ~]# cp -p services/search.py /root/backup/services-search.py.before-12-4
# 파일 전체를 다시 작성한다 (EOF 줄까지 한 번에 붙여 넣기)
[root@backend ~]# cat > services/search.py <<'EOF'
<- 본문은 위 구성
# 파일이 정확히 들어갔는지 확인한다 (md5, 줄 수, 문법)
[root@backend ~]# md5sum services/search.py; wc -l services/search.py
[root@backend ~]# python -m py_compile services/search.py
<- 문법 확인은 출력이 없으면 정상
# 빠른 확인: 광주(전남광주 12) 11-11~13 검색 → 출처 · 종류별 건수, 앞 5건
[root@backend ~]# python - <<'EOF'
import time
from schemas.search import SearchParams as P
import services.search as s
t = time.perf_counter()
r = s.search(P(sido_code="12", start_date="2026-11-11", end_date="2026-11-13", size=50))
print(f"광주 total={r.total} {(time.perf_counter()-t)*1000:.0f}ms")
cnt = {}
for i in r.items:
    cnt[(i.source, i.category)] = cnt.get((i.source, i.category), 0) + 1
print("출처·종류", cnt)
for i in r.items[:5]:
    print(" ", i.id, i.category, i.name, i.long_term, i.previous_visitors, i.congestion.level, i.congestion.basis, i.congestion.visitors)
EOF
```

> 출처가 db1 인 항목과 db2 인 항목이 함께 세어진다.

```bash
# 코드 변경 후 처리: 소유자 → 서비스 재시작 → 상태 확인
[root@backend ~]# chown -R tourapp:tourapp /opt/tour-backend
[root@backend ~]# systemctl restart tour-backend
[root@backend ~]# sleep 2; systemctl is-active tour-backend; curl -s http://127.0.0.1:8000/health; echo
```

> active 와 /health 응답 JSON 이 나오면 성공

### 5) 검증

```bash
# 12-5 검증을 실행한다 (EOF 줄까지 한 번에 붙여 넣기, 파일로 저장하지 않음)
[root@backend ~]# python - <<'EOF'
import time, collections
from schemas.search import SearchParams as P
import services.search as s
def keys(**kw):
    p = P(**kw); r = s._region_filter(p)
    return (s._festival_keys(p, r) if p.category in ("all", "festival") else []) + \
           (s._place_keys(p, r) if p.category in ("all", "place") else [])
# ① 회귀: 종로구 11-14~16 (12-3: total 153, 모두 DB2)
k = keys(sigungu_code="11110", start_date="2026-11-14", end_date="2026-11-16")
print("① 종로구", collections.Counter((x["src"], x["category"]) for x in k), "| DB2 항목", sum(x["src"] == "db2" for x in k))
# ② 광산구·서구 관광지 11-11~13: 출처, 혼잡도 근거
for sg in ("12330", "12240"):
    k = keys(sigungu_code=sg, category="place", start_date="2026-11-11", end_date="2026-11-13")db1 = [x for x in k if x["db1"]]print(f"② {sg} 관광지 {len(k)} | DB1 행이 붙은 것 {len(db1)} (그중 DB1에만 {sum(x['src']=='db1' for x in k)})","| 근거", collections.Counter(x["congestion"].basis for x in k))for x in db1[:3]:c = x["congestion"]print("    ", x["src"], x["id"], x["db1"]["name"], c.level, c.basis, c.visitors, c.b
ase_year, c.base_month)
# ③ 혼잡도 근거 분포
for tag, kw in (("서울 오늘", dict(sido_code="11")), ("전남광주 오늘", dict(sido_code="12")),("분당구 오늘", dict(sigungu_code="41135")), ("서울 지난날 2025-11-14", dict(sido_code="11", start_date="2025-11-14"))):k = keys(category="place", **kw)print("③", tag, len(k), collections.Counter(x["congestion"].basis for x in k))
# ④ 축제 전년 방문객 (날짜 없음 = 끝나지 않은 축제, 전국)
r = s.search(P(category="festival", size=50))
pv = [i for i in r.items if i.previous_visitors]
print("④ 축제", r.total, "| 첫 50건 중 전년 방문객 있음", len(pv), [(i.id, i.name, i.previous_visitors) for i in pv[:3]])
# ⑤ 키워드 한옥 (12-3: 36건)
k = keys(keyword="한옥")
print("⑤ 한옥", len(k), collections.Counter((x["src"], x["category"]) for x in k))
# ⑥ 상세: 합친 장소 / DB1 관광지 / DB1 축제 / 옛 id 형식
for i in ("db2-126508", "db1-p251", "db1-f1010", "db1-251"):
    d = s.get_place_detail(i)
    if d is None:
        print("⑥", i, "→ None (404)"); continue
    print("⑥", i, d.source, d.category, d.name, "| jibun", d.jibun_address, "| manager", d.manager,"| 혼잡도", d.congestion.level, d.congestion.basis, d.congestion.visitors,"| 예측", len(d.congestion_forecast), "| 전년", d.previous_visitors, "| 시설", d.facilities)
# ⑦ 속도
for tag, kw in (("전국 조건 없음", {}), ("전국 30일 medium", dict(start_date="2026-11-10", end_date="2026-12-09", congestion="medium"))):t = time.perf_counter(); r = s.search(P(**kw))print(f"⑦ {tag} total={r.total} {(time.perf_counter()-t)*1000:.0f}ms")
EOF
```

> ① 12-3 때는 total 153, 모두 DB2 였다. DB1 을 합친 뒤 달라진 곳이 있는지 본다

> ③ 근거가 forecast / last_year / past_year / None 으로 나뉘어 세어진다. 지난 날짜는 forecast가 없어야 한다

> ⑤ 12-3 때는 36건

> ⑥ db1-251(옛 id 형식)은 「→ None (404)」

```bash
# ⑦ API 경유로 확인한다: DB1 상세 200, 옛 형식 404, Frontend 경유 광주 검색
[root@backend ~]# curl -s -o /dev/null -w '⑦ db1-p251 %{http_code}\n' http://127.0.0.1:8000/api/places/db1-p251
```

> 200 이면 성공

```bash
[root@backend ~]# curl -s -o /dev/null -w '⑦ db1-251 %{http_code}\n' http://127.0.0.1:8000/api/places/db1-251
```

> 404 이면 성공

```bash
[root@backend ~]# curl -sk -o /dev/null -w '⑦ Frontend 광주 %{http_code} %{time_total}s\n'
'https://10.10.56.100/api/search?sido_code=12&start_date=2026-11-11&end_date=2026-11-13'
```

> Frontend(Nginx, 10.10.56.100) 를 거쳐 응답 코드와 걸린 시간이 나온다

```bash
# 실행하면서 생긴 캐시 폴더를 정리하고 소유자를 맞춘다
[root@backend ~]# rm -rf services/__pycache__ schemas/__pycache__ db/__pycache__ config/__pycache__
[root@backend ~]# chown -R tourapp:tourapp /opt/tour-backend
```

## 13. API 라우트 작성

- 주소(라우트) 세 개를 만들어 main.py 에 연결합니다 — /health(서버 · DB 상태), /api/search(통합검색), /api/places/{id}(상세).
- 라우트는 조건을 받아 12장 · 146쪽의 서비스 함수를 부르기만 합니다.

### 1) /health 라우트 작성

```bash
# api/routes/health.py 가 비어 있는지 확인한다
[root@backend ~]# wc -c < api/routes/health.py
  > 0
```

> 0 이 나와야 정상

```bash
# api/routes/health.py 를 작성한다
[root@backend ~]# cat > api/routes/health.py << 'EOF'
  > # GET /health : API 서버와 DB1·DB2 연결 상태를 알려 주는 라우트
  > from concurrent.futures import ThreadPoolExecutor
  > from typing import Literal
  >
  > from fastapi import APIRouter
  > from pydantic import BaseModel, Field
  >
  > from db import mariadb, mongodb
  >
  > # 이 파일의 주소들을 묶는 라우터 (13-2에서 main.py에 연결)
  > router = APIRouter(tags=["health"])
  >
  >
  > class HealthResponse(BaseModel):
  >     """GET /health 응답 형식"""
  >
  >     status: Literal["ok", "degraded"] = Field(
  >         description="ok: 모두 정상, degraded: DB 중 하나 이상 연결 안 됨"
  >     )
  >     mariadb: bool = Field(description="DB1(MariaDB) 연결 여부")
  >     mongodb: bool = Field(description="DB2(MongoDB) 연결 여부")
  >
  >
  > @router.get("/health", response_model=HealthResponse, summary="서버·DB 연결 상태 확인")
  > def health() -> HealthResponse:
  >     # 두 DB를 동시에 확인 (하나씩 하면 둘 다 꺼졌을 때 시간이 2배 걸림)
  >     with ThreadPoolExecutor(max_workers=2) as pool:
  >         maria_job = pool.submit(mariadb.ping)
  >         mongo_job = pool.submit(mongodb.ping)
  >         maria_ok = maria_job.result()
  >         mongo_ok = mongo_job.result()
  >
  >     # 상태 코드는 항상 200 (API 서버는 살아 있음). DB 상태는 본문으로 알려 줌
  >     return HealthResponse(
  >         status="ok" if (maria_ok and mongo_ok) else "degraded",
  >         mariadb=maria_ok,
  >         mongodb=mongo_ok,
  >     )
  > EOF
# 작성된 내용을 확인한다
[root@backend ~]# cat api/routes/health.py
```

> 마지막 줄이 ) 인지 확인

```bash
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile api/routes/health.py
```

> 출력이 없으면 정상

```bash
# 문법 확인 때 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf api/routes/__pycache__
```

### 2) main.py 에 라우트 연결

```bash
# 현재 main.py 내용을 확인한다 (5장 · 126쪽에서 작성한 임시 /health 가 있음)
[root@backend ~]# cat main.py
# main.py 를 새로 작성한다 (기존 내용을 덮어씀)
[root@backend ~]# cat > main.py << 'EOF'
  > # FastAPI 앱의 시작점: 앱을 만들고 각 기능(라우터)을 연결한다
  > from contextlib import asynccontextmanager
  >
  > from fastapi import FastAPI
  >
  > from api.routes import health
  > from db import mongodb
  >
  >
  > @asynccontextmanager
  > async def lifespan(app: FastAPI):
  >     # ----- 서버가 시작할 때 -----
  >     # (14장에서 로그 설정을 여기에 추가)
  >     yield
  >     # ----- 서버가 종료할 때 -----
  >     # MongoDB 연결 정리 (10장의 close)
  >     mongodb.close()
  >
  >
  > # FastAPI 앱 생성 (title은 /docs 문서 화면에 표시되는 이름)
  > app = FastAPI(
  >     title="Tour Search API",
  >     description="관광 및 축제 통합 검색 시스템 Backend API",
  >     version="0.1.0",
  >     lifespan=lifespan,
  > )
  >
  > # ===== 라우터 연결 =====
  > app.include_router(health.router)   # GET /health
  > # app.include_router(search.router) # GET /api/search        (13-4, 정제 후)
  > # app.include_router(places.router) # GET /api/places/{id}   (13-5, 정제 후)
  > EOF
# 작성된 내용을 확인한다
[root@backend ~]# cat main.py
```

> 마지막 줄이 # app.include_router(places.router) ... 인지 확인

```bash
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile main.py
```

> 출력이 없으면 정상

```bash
# 문법 확인 때 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf __pycache__
```

### 3) /health 등록 검증

```bash
# [확인 1] API 문서 기준으로 등록된 주소와 방식(GET 등) 목록을 본다
[root@backend ~]# python -c "
import main
paths = main.app.openapi()['paths']
for p, methods in paths.items():
    print(p, list(methods))
print('등록된 주소 개수 :', len(paths))
"
```

> 이 시점에는 /health 하나만 연결돼 있다

```bash
# [확인 2] API 문서(/docs)에 표시될 /health 정보를 본다
[root@backend ~]# python -c "
import main
info = main.app.openapi()['paths']['/health']['get']
print('요약       :', info['summary'])
print('응답 형식 :', info['responses']['200']['content']['application/json']['schema'])
"
# [확인 3] /health 함수를 직접 불러서 응답 내용과 걸린 시간을 본다
[root@backend ~]# python -c "
import time
from api.routes.health import health
t = time.monotonic()
result = health()
print('응답 JSON :', result.model_dump_json())
print('걸린 시간 :', f'{time.monotonic() - t:.1f}초')
"
```

> status · mariadb · mongodb 세 값이 JSON 으로 나온다

```bash
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf __pycache__ api/__pycache__ api/routes/__pycache__ db/__pycache__ config/__pycache__
```

### 4) /api/search 라우트 작성

```bash
# 변경 전 파일을 백업한다
[root@backend ~]# mkdir -p /root/backup/tour-backend
[root@backend ~]# cp -p main.py /root/backup/tour-backend/main.py.before-13-4
# 라우트 파일을 작성한다 (EOF 줄까지 한 번에 붙여 넣기)
[root@backend ~]# cat > api/routes/search.py <<'EOF'
  > # GET /api/search: 관광지·축제 통합 검색
  > # 기준 문서: 프로젝트 「검색 API 규격 + Backend 할 일」 v2.1 (2장 요청, 3-A 응답)
  > from typing import Annotated
  >
  > from fastapi import APIRouter, Query
  >
  > from schemas.search import ErrorResponse, SearchParams, SearchResponse
  > from services import search as search_service
  >
  > router = APIRouter(prefix="/api", tags=["search"])
  >
  >
  > @router.get(
  >     "/search",
  >     response_model=SearchResponse,
  >     summary="관광지·축제 통합 검색",
  >     description="날짜·지역·종류·혼잡도·키워드로 관광지와 축제를 함께 찾는다. "
  >                 "정의되지 않은 이름(예: time, region)이 오면 422.",
  >     responses={503: {"model": ErrorResponse, "description": "DB 연결 실패"}},
  > )
  > def search(params: Annotated[SearchParams, Query()]) -> SearchResponse:
  >     # 검색 조건 9개는 SearchParams가 검사한다 (11장). 조회·정렬·페이지는 services/search.py
  (12장)
  >     # def(동기 함수)로 두면 FastAPI가 별도 스레드에서 실행 → DB를 기다리는 동안 다른 요청을
  막지 않음
  >     return search_service.search(params)
  > EOF
[root@backend ~]# md5sum api/routes/search.py; wc -l api/routes/search.py
# main.py 를 고친다: import 에 search 추가, 42줄 앞의 '# ' 제거 (그 두 줄만 바뀜)
[root@backend ~]# sed -i 's/^from api\.routes import health$/from api.routes import health,search/' main.py
[root@backend ~]# sed -i 's/^# \(app\.include_router(search\.router)\)/\1/' main.py
[root@backend ~]# grep -n "from api.routes\|include_router" main.py
```

> import 줄에 search 가 보이고, include_router(search.router) 줄 앞의 # 가 없어야 함

```bash
# 문법을 확인하고 등록된 주소 목록을 본다 (서버는 띄우지 않음)
[root@backend ~]# python -m py_compile api/routes/search.py main.py
[root@backend ~]# python -c "from main import app; print(sorted(app.openapi()['paths']))"
```

> 목록에 /api/search 가 보이면 성공

```bash
# 코드 변경 후 처리: 소유자 → 서비스 재시작 → 상태 확인
[root@backend ~]# chown -R tourapp:tourapp /opt/tour-backend
[root@backend ~]# systemctl restart tour-backend
[root@backend ~]# sleep 2; systemctl is-active tour-backend; curl -s http://127.0.0.1:8000/health; echo
```

> active 와 /health 응답 JSON 이 나오면 성공

```bash
# ① 정상 검색: 종로구 11-14~16, 2건만 (한글 그대로 보기)
[root@backend ~]# curl -s 'http://127.0.0.1:8000/api/search?sigungu_code=11110&start_date=2026-11-14&end_date=2026-11-16&size=2' | python -m json.tool --no-ensure-ascii | head -60
```

> page, size, total, congestion_applied_to, items 가 보이면 성공

```bash
# ② 상태 코드와 걸린 시간: 서울 전체(오늘), 전국 30일 medium
[root@backend ~]# curl -s -o /dev/null -w '② 서울 %{http_code} %{time_total}s\n' 'http://127.0.0.1:8000/api/search?sido_code=11'
[root@backend ~]# curl -s -o /dev/null -w '② 전국30일 %{http_code} %{time_total}s\n' 'htt
p://127.0.0.1:8000/api/search?start_date=2026-11-10&end_date=2026-12-09&congestion=medium'
```

> 둘 다 200.

```bash
# ③ 잘못된 요청은 422: 옛 이름 time · region, 날짜 역순
[root@backend ~]# for q in 'time=10' 'region=11' 'start_date=2026-11-16&end_date=2026-11-1
4'; do
  curl -s -o /dev/null -w "③ $q → %{http_code}\n" "http://127.0.0.1:8000/api/search?$q"
done
```

> 세 줄 모두 422 이면 성공

```bash
[root@backend ~]# curl -s 'http://127.0.0.1:8000/api/search?time=10' | python -m json.tool --no-ensure-ascii | head -12
# ④ Frontend(Nginx) 경유: 브라우저와 같은 길
[root@backend ~]# curl -sk -o /dev/null -w '④ Frontend 경유 %{http_code} %{time_total}s\n'
'https://10.10.56.100/api/search?sido_code=11&size=1'
```

> 200 이면 성공

```bash
# ⑤ 요청 기록이 로그에 남는지 본다
[root@backend ~]# tail -n 4 logs/app.log
```

> 방금 보낸 /api/search 요청 줄이 보이면 성공

### 5) /api/places/{id} 라우트 작성

```bash
# 변경 전 파일을 백업한다
[root@backend ~]# cp -p main.py /root/backup/tour-backend/main.py.before-13-5
# 라우트 파일을 작성한다 (EOF 줄까지 한 번에 붙여 넣기)
[root@backend ~]# cat > api/routes/places.py <<'EOF'
  > # GET /api/places/{id}: 관광지·축제 상세
  > # 기준 문서: 프로젝트 「검색 API 규격 + Backend 할 일」 v2.1 (3-B 상세 응답)
  > from typing import Annotated
  >
  > from fastapi import APIRouter, HTTPException, Path
  >
  > from schemas.search import ErrorResponse, PlaceDetail
  > from services import search as search_service
  >
  > router = APIRouter(prefix="/api", tags=["places"])
  >
  >
  > @router.get(
  >     "/places/{id}",
  >     response_model=PlaceDetail,
  >     summary="관광지·축제 상세",
  >     description="검색 결과의 id(db1-번호 / db2-contentid)로 상세 정보와 30일 혼잡도 예측을
  돌려준다. "
  >                 "없는 id면 404.",
  >     responses={
  >         404: {"model": ErrorResponse, "description": "없는 id"},
  >         503: {"model": ErrorResponse, "description": "DB 연결 실패"},
  >     },
  > )
  > def get_place(
  >     id: Annotated[str, Path(max_length=40, description="검색 결과의 id. 예: db2-12650
  8")],
  > ) -> PlaceDetail:
  >     # 조회는 services/search.py (12장). 찾지 못하면 None → 404
  >     detail = search_service.get_place_detail(id)
  >     if detail is None:
  >         raise HTTPException(status_code=404, detail="해당 id의 관광지·축제가 없습니다.")
  >     return detail
  > EOF
[root@backend ~]# md5sum api/routes/places.py; wc -l api/routes/places.py
# main.py 를 고친다: import 에 places 추가, 43줄 앞의 '# ' 제거 (그 두 줄만 바뀜)
[root@backend ~]# sed -i 's/^from api\.routes import health, search$/from api.routes importhealth, places, search/' main.py
[root@backend ~]# sed -i 's/^# \(app\.include_router(places\.router)\)/\1/' main.py
[root@backend ~]# grep -n "from api.routes\|include_router" main.py
```

> import 줄에 places 가 보이고, include_router(places.router) 줄 앞의 # 가 없어야 함

```bash
# 문법을 확인하고 등록된 주소 목록을 본다
[root@backend ~]# python -m py_compile api/routes/places.py main.py
[root@backend ~]# python -c "from main import app; print(sorted(app.openapi()['paths']))"
```

> 목록에 /api/places/{id} 가 보이면 성공

```bash
# 코드 변경 후 처리: 소유자 → 서비스 재시작 → 상태 확인
[root@backend ~]# chown -R tourapp:tourapp /opt/tour-backend
[root@backend ~]# systemctl restart tour-backend
[root@backend ~]# sleep 2; systemctl is-active tour-backend; curl -s http://127.0.0.1:8000/health; echo
```

> active 와 /health 응답 JSON 이 나오면 성공

```bash
# ① 관광지 상세 (12-3 에서 본 윤이상 기념공원): 주요 필드만 출력한다
[root@backend ~]# curl -s http://127.0.0.1:8000/api/places/db2-1001011 | python -c "
import json, sys; d = json.load(sys.stdin)
print('①', d['id'], d['category'], d['name'], d['congestion'], '| 예측', len(d['congestion_forecast']), d['congestion_forecast'][:2])print('   jibun', d['jibun_address'], '| manager', d['manager'], d['manager_tel'], '| facili
ties', d['facilities'])"
# ② 축제 상세
[root@backend ~]# curl -s http://127.0.0.1:8000/api/places/db2-1004281 | python -c "
import json, sys; d = json.load(sys.stdin)
print('②', d['category'], d['name'], d['start_date'], d['end_date'], d['long_term'], d['manager_tel'], d['place'], d['congestion_forecast'])"
```

> category 가 festival 이고 congestion_forecast 는 빈 목록

```bash
# ③ 없는 id → 404 (DB2 에 없는 번호, 아직 DB1 상세 전, 형식이 다른 값)
[root@backend ~]# for id in db2-0 db1-1 abc; do
  curl -s -o /dev/null -w "③ $id → %{http_code}\n" "http://127.0.0.1:8000/api/places/$id"
done
```

> 세 줄 모두 404 이면 성공

```bash
[root@backend ~]# curl -s http://127.0.0.1:8000/api/places/db2-0; echo
  > {"detail":"해당 id의 관광지·축제가 없습니다."}
# ④ Frontend(Nginx) 경유
[root@backend ~]# curl -sk -o /dev/null -w '④ Frontend 경유 %{http_code} %{time_total}s\n'
'https://10.10.56.100/api/places/db2-1001011'
```

> 200 이면 성공

### 6) API 문서(/docs) 최종 확인

```bash
# ① /docs 가 Backend 안에서는 열리는지 본다
[root@backend ~]# curl -s -o /dev/null -w '① /docs %{http_code}\n' http://127.0.0.1:8000/docs
```

> 200 이면 성공

```bash
# ② 설명서 내용을 본다: 주소별 요청 매개변수, 응답 코드
[root@backend ~]# curl -s http://127.0.0.1:8000/openapi.json | python -c "
import json, sys; o = json.load(sys.stdin)
print('② 제목', o['info']['title'], o['info'].get('version'))
for path, ops in sorted(o['paths'].items()):
    for m, op in ops.items():
        ps = [p['name'] for p in op.get('parameters', [])]
        print(' ', m.upper(), path, '|', op.get('summary'), '| 매개변수', len(ps), ps, '| 응
답', sorted(op['responses']))
print('② 응답 모델', sorted(o['components']['schemas']))"
```

> 제목 Tour Search API 0.1.0. GET /api/search 는 매개변수 9개, GET /api/places/{id} 는 1개

```bash
# ③ Frontend(Nginx) 경유로는 FastAPI 설명서가 안 보여야 한다
[root@backend ~]# curl -sk -o /dev/null -w '③ Frontend /docs %{http_code}\n' https://10.10.56.100/docs
[root@backend ~]# curl -sk https://10.10.56.100/docs | grep -ci swagger
  > 0
```

> swagger 글자 수가 0 이면 성공

## 14. 오류 처리 및 로그 설정

- 로그를 콘솔과 파일(logs/app.log)에 함께 남기고, 오류 종류별로 정리된 JSON 응답(503 / 422 /500)을 돌려주며, 요청마다 「누가 · 무엇을 · 결과 · 걸린 시간」을 기록합니다.

### 1) 로그 설정 모듈 작성

```bash
# config/log.py 가 아직 없는지 확인한다
[root@backend ~]# ls -l config/log.py
```

> "No such file" 이 정상

```bash
# config/log.py 를 작성한다
[root@backend ~]# cat > config/log.py << 'EOF'
  > # 로그 설정: 콘솔(15장 이후 journalctl로 확인)과 파일(logs/app.log)에 함께 기록
  > import logging
  > from logging.handlers import RotatingFileHandler
  >
  > from config.settings import BASE_DIR
  >
  > LOG_DIR = BASE_DIR / "logs"            # /opt/tour-backend/logs
  > LOG_FILE = LOG_DIR / "app.log"         # /opt/tour-backend/logs/app.log
  > LOGGER_NAME = "tour_backend"           # 이 프로젝트 로그의 최상위 이름
  >
  > # 로그 한 줄의 모양: 2026-11-06 20:50:00,123 [INFO] tour_backend.request: 내용
  > LOG_FORMAT = "%(asctime)s [%(levelname)s] %(name)s: %(message)s"
  >
  > MAX_BYTES = 5 * 1024 * 1024            # 파일 하나의 최대 크기 (5MB)
  > BACKUP_COUNT = 5                       # 넘긴 파일 보관 개수 (app.log.1 ~ app.log.5)
  >
  >
  > def setup_logging(level: str = "INFO") -> logging.Logger:
  >     """프로젝트 로그를 설정한다. 서버가 시작할 때 한 번 부른다."""
  >     logger = logging.getLogger(LOGGER_NAME)
  >
  >     # 이미 설정되어 있으면 그대로 사용 (같은 로그가 두 번씩 찍히지 않도록)
  >     if logger.handlers:
  >         return logger
  >
  >     logger.setLevel(level)
  >     formatter = logging.Formatter(LOG_FORMAT)
  >
  >     # 파일 기록: 5MB마다 새 파일로 넘김, 한글이 깨지지 않게 utf-8
  >     LOG_DIR.mkdir(exist_ok=True)
  >     file_handler = RotatingFileHandler(
  >         LOG_FILE, maxBytes=MAX_BYTES, backupCount=BACKUP_COUNT, encoding="utf-8"
  >     )
  >     file_handler.setFormatter(formatter)
  >
  >     # 콘솔 기록: systemd 실행 시 journalctl로 볼 수 있음
  >     console_handler = logging.StreamHandler()
  >     console_handler.setFormatter(formatter)
  >
  >     logger.addHandler(file_handler)
  >     logger.addHandler(console_handler)
  >
  >     # 상위(루트) 로그로 넘기지 않음 (다른 라이브러리 로그와 섞여 두 번 찍히지 않도록)
  >     logger.propagate = False
  >     return logger
  >
  >
  > def get_logger(name: str) -> logging.Logger:
  >     """기능별 로그 객체를 돌려준다. 예: get_logger("request") → tour_backend.request"""
  >     return logging.getLogger(f"{LOGGER_NAME}.{name}")
  > EOF
# 작성된 내용을 확인한다
[root@backend ~]# cat config/log.py
```

> 마지막 줄이 return logging.getLogger(...) 인지 확인

```bash
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile config/log.py
```

> 출력이 없으면 정상

```bash
# 로그 설정을 실제로 불러서 한 줄 기록해 본다
[root@backend ~]# python -c "
from config.log import setup_logging, get_logger
setup_logging()
get_logger('check').info('14-1 로그 설정 확인')
"
```

> 콘솔에 한 줄이 출력됨

```bash
# 파일에도 같은 줄이 기록되었는지 확인한다
[root@backend ~]# cat logs/app.log
```

> 콘솔에 나온 것과 같은 줄이 있으면 성공

```bash
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf config/__pycache__
```

### 2) 오류 처리기 작성

```text
오류                    응답 코 사용자에게 가는 내용                                 로그
                      드
DB 연결 실패(DBConnecti 503       「데이터베이스에 연결할 수 없습니다. 잠시 후 다              ERROR, 어떤 DB 가 왜
onError)                      시 시도해 주세요.」                              실패했는지
검색 조건 검증 실패           422     FastAPI 기본 형식 그대로                        WARNING
예상하지 못한 오류            500     「서버 내부 오류가 발생했습니다.」                      ERROR, 오류 위치 전체
```

```bash
# api/errors.py 가 아직 없는지 확인한다
[root@backend ~]# ls -l api/errors.py
```

> "No such file" 이 정상

```bash
# api/errors.py 를 작성한다
[root@backend ~]# cat > api/errors.py << 'EOF'
  > # 오류 처리기: 오류 종류별로 정리된 JSON 응답을 돌려주고 로그를 남긴다
  > from fastapi import FastAPI, Request
  > from fastapi.exception_handlers import request_validation_exception_handler
  > from fastapi.exceptions import RequestValidationError
  > from fastapi.responses import JSONResponse
  >
  > from config.log import get_logger
  > from db import DBConnectionError
  >
  > logger = get_logger("error")
  >
  > # 사용자(Frontend)에게 보여 줄 문구. 내부 정보(DB 주소, 코드 위치)는 넣지 않음
  > DB_UNAVAILABLE_MESSAGE = "데이터베이스에 연결할 수 없습니다. 잠시 후 다시 시도해 주세요."
  > INTERNAL_ERROR_MESSAGE = "서버 내부 오류가 발생했습니다."
  >
  >
  > async def db_connection_error_handler(request: Request, exc: DBConnectionError) -> JSONResponse:
  >     """DB 연결 실패 → 503 (서비스 일시 중단)"""
  >     # 로그에는 어떤 DB가 왜 실패했는지 자세히 기록
  >     logger.error("DB 연결 실패: %s %s → %s", request.method, request.url.path, exc)
  >     return JSONResponse(status_code=503, content={"detail": DB_UNAVAILABLE_MESSAGE})
  >
  >
  > async def validation_error_handler(request: Request, exc: RequestValidationError) -> JSONResponse:
  >     """검색 조건 검증 실패 → 422 (응답은 FastAPI 기본 형식 유지, 로그만 추가)"""
  >     logger.warning("입력 검증 실패: %s %s → %s", request.method, request.url.path, exc.er
  rors())
  >     return await request_validation_exception_handler(request, exc)
  >
  >
  > async def unhandled_error_handler(request: Request, exc: Exception) -> JSONResponse:
  >     """예상하지 못한 오류 → 500 (오류 위치 전체를 로그에 기록)"""
  >     logger.error("처리되지 않은 오류: %s %s", request.method, request.url.path, exc_info=
  exc)
  >     return JSONResponse(status_code=500, content={"detail": INTERNAL_ERROR_MESSAGE})
  >
  >
  > def register_exception_handlers(app: FastAPI) -> None:
  >     """앱에 오류 처리기를 등록한다. (14-4에서 main.py가 부름)"""
  >     app.add_exception_handler(DBConnectionError, db_connection_error_handler)
  >     app.add_exception_handler(RequestValidationError, validation_error_handler)
  >     app.add_exception_handler(Exception, unhandled_error_handler)
  > EOF
# 작성된 내용을 확인한다
[root@backend ~]# cat api/errors.py
```

> 마지막 줄이 app.add_exception_handler(Exception, ...) 인지 확인

```bash
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile api/errors.py
```

> 출력이 없으면 정상

```bash
# 불러와지는지 확인한다
[root@backend ~]# python -c "from api.errors import register_exception_handlers; print('O
K')"
  > OK
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf api/__pycache__ config/__pycache__ db/__pycache__
```

### 3) 요청 기록 미들웨어 작성

```bash
# api/middleware.py 가 아직 없는지 확인한다
[root@backend ~]# ls -l api/middleware.py
```

> "No such file" 이 정상

```bash
# api/middleware.py 를 작성한다
[root@backend ~]# cat > api/middleware.py << 'EOF'
  > # 요청 기록 미들웨어: 요청마다 "누가, 무엇을, 결과, 걸린 시간"을 로그에 남긴다
  > import logging
  > import time
  >
  > from fastapi import FastAPI, Request
  >
  > from config.log import get_logger
  >
  > logger = get_logger("request")
  >
  >
  > def _client_ip(request: Request) -> str:
  >     """요청한 곳의 IP. Nginx가 넘겨준 실제 사용자 IP(X-Forwarded-For)가 있으면 그 값을 쓴
  다."""
  >     forwarded = request.headers.get("x-forwarded-for")
  >     if forwarded:
  >         # "사용자IP, 중간프록시IP, ..." 형태이므로 맨 앞이 실제 사용자
  >         return forwarded.split(",")[0].strip()
  >     return request.client.host if request.client else "-"
  >
  >
  > def _target(request: Request) -> str:
  >     """주소 + 검색 조건. 예: /api/search?region=1&page=2"""
  >     query = request.url.query
  >     return f"{request.url.path}?{query}" if query else request.url.path
  >
  >
  > async def log_requests(request: Request, call_next):
  >     """모든 요청을 처리 전후로 감싸서 결과와 처리 시간을 기록한다."""
  >     start = time.perf_counter()
  >     try:
  >         response = await call_next(request)
  >     except Exception:
  >         # 처리되지 않은 오류: 응답(500)은 14-2의 오류 처리기가 만들고, 여기서는 기록만 함
  >         elapsed_ms = (time.perf_counter() - start) * 1000
  >         logger.error("%s %s %s → 500 (%.0fms)",
  >                      _client_ip(request), request.method, _target(request), elapsed_ms)
  >         raise
  >
  >     elapsed_ms = (time.perf_counter() - start) * 1000
  >     status = response.status_code
  >
  >     # 결과 코드에 따라 로그 수준 결정 (5xx: ERROR, 4xx: WARNING, 그 외: INFO)
  >     if status >= 500:
  >         level = logging.ERROR
  >     elif status >= 400:
  >         level = logging.WARNING
  >     else:
  >         level = logging.INFO
  >
  >     logger.log(level, "%s %s %s → %d (%.0fms)",
  >                _client_ip(request), request.method, _target(request), status, elapsed_m
  s)
  >     return response
  >
  >
  > def register_middleware(app: FastAPI) -> None:
  >     """앱에 요청 기록 미들웨어를 등록한다. (14-4에서 main.py가 부름)"""
  >     app.middleware("http")(log_requests)
  > EOF
# 작성된 내용을 확인한다
[root@backend ~]# cat api/middleware.py
```

> 마지막 줄이 app.middleware("http")(log_requests) 인지 확인

```bash
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile api/middleware.py
```

> 출력이 없으면 정상

```bash
# 불러와지는지 확인한다
[root@backend ~]# python -c "from api.middleware import register_middleware; print('OK')"
  > OK
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf api/__pycache__ config/__pycache__
```

### 4) main.py 에 연결

```bash
# main.py 를 새로 작성한다 (13-2 내용 + 14장 · 159쪽 연결)
[root@backend ~]# cat > main.py << 'EOF'
  > # FastAPI 앱의 시작점: 앱을 만들고 각 기능(라우터)을 연결한다
  > from contextlib import asynccontextmanager
  >
  > from fastapi import FastAPI
  >
  > from api.errors import register_exception_handlers
  > from api.middleware import register_middleware
  > from api.routes import health
  > from config.log import get_logger, setup_logging
  > from db import mongodb
  >
  > # ===== 로그 설정 (앱을 만들기 전에 가장 먼저) =====
  > setup_logging()
  > logger = get_logger("app")
  >
  >
  > @asynccontextmanager
  > async def lifespan(app: FastAPI):
  >     # ----- 서버가 시작할 때 -----
  >     logger.info("Tour Search API 시작")
  >     yield
  >     # ----- 서버가 종료할 때 -----
  >     # MongoDB 연결 정리 (10장의 close)
  >     mongodb.close()
  >     logger.info("Tour Search API 종료")
  >
  >
  > # FastAPI 앱 생성 (title은 /docs 문서 화면에 표시되는 이름)
  > app = FastAPI(
  >     title="Tour Search API",
  >     description="관광 및 축제 통합 검색 시스템 Backend API",
  >     version="0.1.0",
  >     lifespan=lifespan,
  > )
  >
  > # ===== 오류 처리기·요청 기록 연결 (14장) =====
  > register_exception_handlers(app)   # 503 / 422 / 500 응답과 로그
  > register_middleware(app)           # 요청마다 결과와 처리 시간 기록
  >
  > # ===== 라우터 연결 =====
  > app.include_router(health.router)      # GET /health
  > # app.include_router(search.router)    # GET /api/search      (13-4, 정제 후)
  > # app.include_router(places.router)    # GET /api/places/{id} (13-5, 정제 후)
  > EOF
# 작성된 내용을 확인한다
[root@backend ~]# cat main.py
```

> 마지막 줄이 # app.include_router(places.router) ... 인지 확인

```bash
# 문법 오류를 확인한다
[root@backend ~]# python -m py_compile main.py
```

> 출력이 없으면 정상

```bash
# 앱에 오류 처리기와 미들웨어가 등록되었는지 확인한다
[root@backend ~]# python -c "
import main
print('오류 처리기 :', [k.__name__ for k in main.app.exception_handlers])
print('미들웨어 수 :', len(main.app.user_middleware))
print('등록된 주소 :', list(main.app.openapi()['paths']))
"
```

> 오류 처리기 목록에 DBConnectionError · RequestValidationError · Exception 이 보이고, 미들웨어 수가 1 이면 성공

```bash
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf __pycache__ api/__pycache__ api/routes/__pycache__ db/__pycache__ config/__pycache__ schemas/__pycache__
```

### 5) 검증

```bash
# 오류 처리기와 미들웨어를 가짜 요청으로 직접 불러서 확인한다
[root@backend ~]# python -c "
import asyncio
from starlette.requests import Request
from starlette.responses import Response
from fastapi.exceptions import RequestValidationError
from api.errors import db_connection_error_handler, validation_error_handler, unhandled_error_handlerfrom api.middleware import log_requestsfrom config.log import setup_loggingfrom db import DBConnectionErrorsetup_logging()
# 가짜 요청 만들기 (Frontend 10.10.56.100에서 온 요청처럼)
def make_request(path, query=b'', headers=None):
    return Request({
        'type': 'http', 'method': 'GET', 'path': path, 'query_string': query,
        'headers': headers or [], 'client': ('10.10.56.100', 50000),
        'server': ('10.10.56.101', 8000), 'scheme': 'http', 'root_path': '',
    })
async def check():
    # ① DB 연결 실패 → 503
    r = await db_connection_error_handler(make_request('/api/search'), DBConnectionError('MariaDB 연결 실패: 확인용'))print('① 응답 :', r.status_code, r.body.decode())# ② 입력 검증 실패(page=0) → 422exc = RequestValidationError([{'type': 'greater_than_equal', 'loc': ('query', 'page'),'msg': 'Input should be greater than or equal to 1', 'input': '0'}])r = await validation_error_handler(make_request('/api/search', b'page=0'), exc)print('② 응답 :', r.status_code, r.body.decode())# ③ 예상 못 한 오류(0으로 나누기) → 500try:1 / 0except ZeroDivisionError as e:r = await unhandled_error_handler(make_request('/api/places/1'), e)print('③ 응답 :', r.status_code, r.body.decode())# ④ 미들웨어: 정상 요청 (Nginx가 실제 사용자 IP 203.0.113.7을 넘겨준 경우)async def ok_next(req):return Response(status_code=200)await log_requests(make_request('/health', headers=[(b'x-forwarded-for', b'203.0.113.7,10.10.56.100')]), ok_next)# ⑤ 미들웨어: 처리 중 오류가 난 경우async def error_next(req):raise RuntimeError('확인용 오류')try:await log_requests(make_request('/api/search'), error_next)except RuntimeError:print('⑤ 미들웨어가 오류를 기록한 뒤 다음 단계로 넘김')asyncio.run(check())"
```

> ① 503 / ② 422 / ③ 500 이 차례로 나온다

> ④ 로그에 IP 가 203.0.113.7 로 적혀야 한다 (맨 앞이 실제 사용자)

> ⑤ 「미들웨어가 오류를 기록한 뒤 다음 단계로 넘김」이 출력된다

```bash
# 로그 파일에 기록된 내용을 확인한다 (마지막 30줄)
[root@backend ~]# tail -n 30 logs/app.log
```

> 위 다섯 가지가 ERROR · WARNING · INFO 줄로 남아 있으면 성공

```bash
# 실행하면서 생긴 캐시 폴더를 정리한다
[root@backend ~]# rm -rf __pycache__ api/__pycache__ api/routes/__pycache__ db/__pycache__ config/__pycache__
```

## 15. 서비스 등록(systemd)

- API 서버를 systemd 서비스 tour-backend 로 등록합니다.
- 실행 계정은 tourapp, 포트는 8000 이고, 비정상 종료되면 3초 뒤 자동으로 다시 시작하며, 재부팅 후에도 자동으로 켜집니다.

### 1) 서비스 등록 전 확인

```bash
# 가상환경을 끈다
[root@backend ~]# deactivate
```

> 프롬프트 앞의 (venv) 가 사라짐

```bash
# 프로젝트 폴더로 이동한다
[root@backend ~]# cd /opt/tour-backend
# python 이 OS Python 을 가리키는지 확인한다
[root@backend ~]# which python3
```

> /usr/bin/python 또는 /usr/bin/python3

```bash
# 서비스가 아직 등록되지 않았는지 확인한다
[root@backend ~]# systemctl status tour-backend
```

> "could not be found" 가 정상

```bash
# 8000번 포트를 쓰는 프로그램이 없는지 확인한다
[root@backend ~]# ss -tlnp | grep ':8000'
```

> 출력이 없어야 정상

```bash
# 서비스가 실행할 Python 과 uvicorn 이 있는지 확인한다
[root@backend ~]# /opt/tour-backend/venv/bin/python --version
[root@backend ~]# /opt/tour-backend/venv/bin/python -m uvicorn --version
# 현재 프로젝트 폴더의 소유자를 확인한다
[root@backend ~]# ls -la /opt/tour-backend
```

> root 와 tourapp 이 섞여 있음

### 2) 프로젝트 폴더 소유자 변경 (root → tourapp)

```bash
# 프로젝트 폴더 전체의 소유자를 tourapp 으로 바꾼다
[root@backend ~]# chown -R tourapp:tourapp /opt/tour-backend
```

> -R: 안쪽 파일 · 폴더까지 모두

```bash
# SELinux 보안 라벨을 기본값으로 복구한다
[root@backend ~]# restorecon -Rv /opt/tour-backend
```

> 복사 · 이동한 파일의 라벨이 달라졌을 경우 대비

```bash
# tourapp 소유가 아닌 파일이 남아 있는지 확인한다
[root@backend ~]# find /opt/tour-backend ! -user tourapp
```

> 출력이 없으면 정상

```bash
# 변경 결과를 확인한다
[root@backend ~]# ls -la /opt/tour-backend
```

> 모든 항목이 tourapp tourapp

```bash
# [tourapp 권한 확인 1] tourapp 이 .env 를 읽고 설정을 불러올 수 있는지 본다
[root@backend ~]# sudo -u tourapp /opt/tour-backend/venv/bin/python -c "
from config.settings import get_settings
print(get_settings().mariadb_host)
"
  > 10.10.56.102
# [tourapp 권한 확인 2] tourapp 이 로그 파일에 쓸 수 있는지 본다
[root@backend ~]# sudo -u tourapp test -w /opt/tour-backend/logs/app.log && echo "쓰기 가능"
  > 쓰기 가능
# [tourapp 권한 확인 3] tourapp 으로 main.py 를 불러올 수 있는지 본다
[root@backend ~]# sudo -u tourapp /opt/tour-backend/venv/bin/python -c "import main; print(main.app.title)"
  > Tour Search API
```

### 3) 서비스 파일 작성

```bash
# 서비스 파일을 두는 위치로 이동하고 확인한다
[root@backend ~]# cd /etc/systemd/system && pwd
  > /etc/systemd/system
# 같은 이름의 서비스 파일이 아직 없는지 확인한다
[root@backend ~]# ls -l tour-backend.service
```

> "No such file" 이 정상

```bash
# 서비스 파일을 작성한다 (/etc/systemd/system/tour-backend.service)
[root@backend ~]# cat > tour-backend.service << 'EOF'
  > [Unit]
  > Description=Tour Search API (FastAPI Backend)
  > After=network-online.target
  > Wants=network-online.target
  >
  > [Service]
  > Type=simple
  > User=tourapp
  > Group=tourapp
  > WorkingDirectory=/opt/tour-backend
  > Environment=PYTHONUNBUFFERED=1
  > ExecStart=/opt/tour-backend/venv/bin/python -m uvicorn main:app --host 0.0.0.0 --port 8000 --no-access-log
  > Restart=on-failure
  > RestartSec=3
  > TimeoutStopSec=10
  >
  > # 보안 강화
  > NoNewPrivileges=true
  > PrivateTmp=true
  > ProtectHome=true
  > ProtectSystem=full
  >
  > [Install]
  > WantedBy=multi-user.target
  > EOF
```

> DB 비밀번호 같은 값은 이 파일에 없다. 설정은 앱이 /opt/tour-backend/.env 에서 읽는다 (15-2 권한 확인 1)

```bash
# 작성된 내용을 확인한다
[root@backend ~]# cat tour-backend.service
# 서비스 파일 문법을 검사한다
[root@backend ~]# systemd-analyze verify /etc/systemd/system/tour-backend.service
```

> 출력이 없으면 정상

```bash
# 파일 권한을 확인한다
[root@backend ~]# ls -l tour-backend.service
```

> -rw-r--r-- root root

```bash
# 프로젝트 폴더로 돌아간다
[root@backend ~]# cd /opt/tour-backend && pwd
  > /opt/tour-backend
```

### 4) 서비스 시작과 자동 실행 등록

```bash
# 새 서비스 파일을 systemd 에 반영한다
[root@backend ~]# systemctl daemon-reload
# 서비스를 시작하고 부팅 시 자동 실행으로 등록한다
[root@backend ~]# systemctl enable --now tour-backend
# 서비스가 완전히 뜰 때까지 2초 기다린다
[root@backend ~]# sleep 2
# 실행 상태를 확인한다
[root@backend ~]# systemctl is-active tour-backend
  > active
# 자동 실행 등록을 확인한다
[root@backend ~]# systemctl is-enabled tour-backend
  > enabled
# 자세한 상태를 확인한다 (실행 계정, 프로세스, 최근 로그)
[root@backend ~]# systemctl status tour-backend --no-pager
# 8000번 포트가 열렸는지 확인한다
[root@backend ~]# ss -tlnp | grep ':8000'
```

> 0.0.0.0:8000, python 프로세스

```bash
# 서비스가 tourapp 계정으로 실행 중인지 확인한다
[root@backend ~]# ps -o user,pid,cmd -C python | grep uvicorn
```

> 첫 칸이 tourapp

```bash
# 서비스 시작 기록을 확인한다 (journal)
[root@backend ~]# journalctl -u tour-backend -n 20 --no-pager
```

### 5) 동작 확인 (curl /health, 로그, 재부팅)

- ① Backend 에서 API 응답 확인

```bash
# /health 응답을 확인한다
[root@backend ~]# curl -s http://127.0.0.1:8000/health; echo
```

> DB2 방화벽이 막혀 있으면 degraded, 약 3초 걸림

```bash
# API 문서 페이지 응답을 확인한다
[root@backend ~]# curl -sI http://127.0.0.1:8000/docs | head -1
  > HTTP/1.1 200 OK
# 없는 주소는 404 로 거절되는지 확인한다
[root@backend ~]# curl -s http://127.0.0.1:8000/no-such-page; echo
  > {"detail":"Not Found"}
```

- ② Frontend 에서 내부망으로 API 접속 확인

```bash
# 지금 접속한 서버가 Frontend 인지 확인한다
[root@frontend ~]# hostname
```

> Frontend 의 호스트 이름

```bash
# Frontend 의 내부망 IP 를 확인한다
[root@frontend ~]# ip -br addr | grep 10.10.56
```

> 10.10.56.100 이 있어야 함

```bash
# Backend /health 응답을 확인한다 (5초 안에 응답이 없으면 포기)
[root@frontend ~]# curl -s -m 5 http://10.10.56.101:8000/health; echo
```

> /health 응답 JSON 이 나오면 성공

- ③ DB1 에서 API 접속이 막히는지 확인

```bash
# 지금 접속한 서버가 DB1 인지 확인한다
[root@dbserver1 ~]# hostname
```

> DB1 의 호스트 이름

```bash
# DB1 의 내부망 IP 를 확인한다
[root@dbserver1 ~]# ip -br addr | grep 10.10.56
```

> 10.10.56.102 가 있어야 함

```bash
# Backend /health 접속을 시도한다
[root@dbserver1 ~]# curl -s -m 5 http://10.10.56.101:8000/health || echo "차단됨 (정상)"
  > 차단됨 (정상)
```

> 5초 안에 실패해야 정상

- ④ Backend 에서 로그 기록 확인

```bash
# 지금 접속한 서버가 Backend 인지 확인한다
[root@backend ~]# hostname
  > backendserver.cloud.com
# 프로젝트 폴더로 이동한다
[root@backend ~]# cd /opt/tour-backend
# 최근 로그 10줄을 확인한다
[root@backend ~]# tail -n 10 logs/app.log
# 로그 파일 소유자를 확인한다
[root@backend ~]# ls -l logs/
```

> tourapp tourapp

- 고친 기록 — /metrics 요청이 계속 들어옴
- 원인: PCP 수집 설정 /etc/pcp/openmetrics/vllm.url 에 8000번 설정이 있어서, 10~20초마다/metrics 요청이 API 서버로 들어와 로그에 쌓였습니다.
- 조치: vllm.url 을 지우지 않고 백업 폴더로 옮긴 뒤 PCP 수집 서비스(pmcd)를 다시 시작했습니다.
- 확인: 40초 뒤 로그에 /metrics 줄이 더 생기지 않습니다(재부팅 뒤에도 ⑥에서 다시 확인).

```bash
# 백업 폴더를 만든다 (root 홈 아래)
[root@backend ~]# mkdir -p /root/backup/pcp-openmetrics
# vllm.url 을 백업 폴더로 옮긴다 (지우지 않음)
[root@backend ~]# mv /etc/pcp/openmetrics/vllm.url /root/backup/pcp-openmetrics/
# 옮겨졌는지 확인한다
[root@backend ~]# grep -rn "8000" /etc/pcp/openmetrics/ ; echo "검색 종료"
```

> 8000번 설정이 더 이상 나오지 않아야 함

```bash
# PCP 수집 서비스를 다시 시작한다 (바뀐 설정을 다시 읽게 함)
[root@backend ~]# systemctl restart pmcd
# PCP 서비스가 정상으로 다시 실행되는지 확인한다
[root@backend ~]# systemctl is-active pmcd
  > active
# 지금 시각을 기억해 두고 40초 동안 기다린다 (이전에는 10~20초마다 요청이 왔음)
[root@backend ~]# date '+%H:%M:%S 이후로 /metrics 기록이 없어야 함'; sleep 40
# 최근 로그를 확인한다
[root@backend ~]# tail -n 5 logs/app.log
```

> 위에 표시한 시각 이후에 /metrics 줄이 없어야 정상

- ⑤ 재시작과 자동 복구 확인

```bash
# [확인 1] 서비스를 재시작하고 상태를 확인한다
[root@backend ~]# systemctl restart tour-backend && sleep 2 && systemctl is-active tour-backend
  > active
# 재시작 후 프로세스 번호를 확인한다
[root@backend ~]# systemctl show -p MainPID tour-backend
```

> 숫자를 기억해 두기

```bash
# [확인 2] 프로세스를 강제로 종료시켜 비정상 종료 상황을 만든다
[root@backend ~]# kill -9 $(systemctl show -p MainPID --value tour-backend)
# 5초 기다린 뒤 자동으로 다시 시작됐는지 확인한다
[root@backend ~]# sleep 5 && systemctl is-active tour-backend && systemctl show -p MainPID tour-backend
```

> active 이고 프로세스 번호가 바뀌어야 함

```bash
# 다시 시작된 서버가 요청에 응답하는지 확인한다
[root@backend ~]# curl -s http://127.0.0.1:8000/health; echo
# systemd 가 자동으로 다시 시작한 기록을 확인한다
[root@backend ~]# journalctl -u tour-backend -n 15 --no-pager
```

- ⑥ 재부팅 후 자동 시작 확인

```bash
# 재부팅한다
[root@backend ~]# reboot
```

> VM 이 다시 켜질 때까지 1~2분 기다린 뒤 다시 로그인

```bash
# 프로젝트 폴더로 이동한다
[root@backend ~]# cd /opt/tour-backend
# [확인 1] API 서버가 자동으로 실행 중인지 본다
[root@backend ~]# systemctl is-active tour-backend
  > active
[root@backend ~]# systemctl is-enabled tour-backend
  > enabled
# [확인 1] /health 응답을 확인한다
[root@backend ~]# curl -s http://127.0.0.1:8000/health; echo
# [확인 1] 이번 부팅에서 서비스가 시작된 기록을 본다
[root@backend ~]# journalctl -u tour-backend -b --no-pager | tail -n 5
```

> -b: 이번 부팅 이후만

```bash
# [확인 2] 방화벽 규칙이 유지되는지 본다
[root@backend ~]# firewall-cmd --list-services
[root@backend ~]# firewall-cmd --list-rich-rules
```

> services: ssh / rich rule 1개

```bash
# [확인 3] 1분 기다린 뒤 /metrics 요청이 다시 오지 않는지 본다
[root@backend ~]# sleep 60; journalctl -u tour-backend -b --no-pager | grep "/metrics"
```

> 출력이 없으면 정상

## 16. Frontend 연동

- 브라우저 요청은 Frontend 의 Nginx 가 받아 /api/ 로 시작하는 주소만
Backend(10.10.56.101:8000)로 넘깁니다.

- 그래서 Nginx 를 거쳐도 상태를 볼 수 있게 Backend 에 /api/health 주소를 하나 더 달고, 프록시 동작과 실제 사용자 IP 기록을 확인합니다.

### 1) Frontend 준비 상태 확인

```bash
# 지금 접속한 서버가 Frontend 인지 확인한다
[root@frontend ~]# hostname
  > frontend.cloud.com
# [확인 1] Nginx 실행 · 자동 시작 여부를 본다
[root@frontend ~]# systemctl is-active nginx
  > active
[root@frontend ~]# systemctl is-enabled nginx
  > enabled
# [확인 1] Nginx 설정 문법을 검사한다
[root@frontend ~]# nginx -t
```

> syntax is ok / test is successful

```bash
# [확인 2·3] /api/ 프록시 설정 내용을 확인한다
[root@frontend ~]# grep -rn -A8 "location /api/" /etc/nginx/
```

> proxy_pass 와 헤더 설정이 보여야 함

```bash
# [확인 4] SELinux: Nginx 가 다른 서버로 접속할 수 있는지 본다
[root@frontend ~]# getsebool httpd_can_network_connect
```

> on

```bash
# [확인 5] 방화벽에 http(80번)가 열려 있는지 본다
[root@frontend ~]# firewall-cmd --list-services
```

> http 가 보여야 함

```bash
# [확인 5] Nginx 가 80번에서 기다리는지 본다
[root@frontend ~]# ss -tlnp | grep ':80 '
```

> 0.0.0.0:80, nginx

### 2) Backend 에 /api/health 추가

```bash
# 서버와 위치를 확인한다
[root@backend ~]# hostname; cd /opt/tour-backend && pwd
  > backendserver.cloud.com
  > /opt/tour-backend
# 수정 전 파일을 백업한다
[root@backend ~]# cp -p api/routes/health.py /root/backup/health.py.before-16-2
# api/routes/health.py 를 다시 작성한다 (주소 줄 하나 추가, 나머지는 13-1 과 같음)
[root@backend ~]# cat > api/routes/health.py << 'EOF'
  > # GET /health : API 서버와 DB1·DB2 연결 상태를 알려 주는 라우트
  > from concurrent.futures import ThreadPoolExecutor
  > from typing import Literal
  >
  > from fastapi import APIRouter
  > from pydantic import BaseModel, Field
  >
  > from db import mariadb, mongodb
  >
  > # 이 파일의 주소들을 묶는 라우터 (main.py에 연결됨)
  > router = APIRouter(tags=["health"])
  >
  >
  > class HealthResponse(BaseModel):
  >     """GET /health 응답 형식"""
  >
  >     status: Literal["ok", "degraded"] = Field(
  >         description="ok: 모두 정상, degraded: DB 중 하나 이상 연결 안 됨"
  >     )
  >     mariadb: bool = Field(description="DB1(MariaDB) 연결 여부")
  >     mongodb: bool = Field(description="DB2(MongoDB) 연결 여부")
  >
  >
  > # /health     : 명세서의 주소 (Backend 직접 확인용)
  > # /api/health : Frontend Nginx를 거쳐 오는 요청용 (16-2에서 추가, 문서에는 표시하지 않음)
  > @router.get("/health", response_model=HealthResponse, summary="서버·DB 연결 상태 확인")
  > @router.get("/api/health", response_model=HealthResponse, include_in_schema=False)
  > def health() -> HealthResponse:
  >     # 두 DB를 동시에 확인 (하나씩 하면 둘 다 꺼졌을 때 시간이 2배 걸림)
  >     with ThreadPoolExecutor(max_workers=2) as pool:
  >         maria_job = pool.submit(mariadb.ping)
  >         mongo_job = pool.submit(mongodb.ping)
  >         maria_ok = maria_job.result()
  >         mongo_ok = mongo_job.result()
  >
  >     # 상태 코드는 항상 200 (API 서버는 살아 있음). DB 상태는 본문으로 알려 줌
  >     return HealthResponse(
  >         status="ok" if (maria_ok and mongo_ok) else "degraded",
  >         mariadb=maria_ok,
  >         mongodb=mongo_ok,
  >     )
  > EOF
# 13-1 파일과 달라진 곳을 확인한다
[root@backend ~]# diff /root/backup/health.py.before-16-2 api/routes/health.py
```

> 주석 2줄 + 주소 줄 1개 추가, 주석 문구 1곳 변경

```bash
# 문법 오류를 확인한다
[root@backend ~]# /opt/tour-backend/venv/bin/python -m py_compile api/routes/health.py
```

> 출력이 없으면 정상

```bash
# 새로 생긴 캐시 파일 등의 소유자를 tourapp 으로 맞춘다
[root@backend ~]# chown -R tourapp:tourapp /opt/tour-backend
# 바뀐 코드를 반영하려고 API 서버를 재시작한다
[root@backend ~]# systemctl restart tour-backend && sleep 2 && systemctl is-active tour-backend
  > active
# 두 주소가 모두 응답하는지 확인한다
[root@backend ~]# curl -s http://127.0.0.1:8000/health; echo
[root@backend ~]# curl -s http://127.0.0.1:8000/api/health; echo
```

> 같은 내용이 두 번 나와야 함

```bash
# API 문서에는 /health 하나만 보이는지 확인한다
[root@backend ~]# curl -s http://127.0.0.1:8000/openapi.json | /opt/tour-backend/venv/bin/python -c "import sys, json; print(list(json.load(sys.stdin)['paths']))"
  > ['/health']
```

### 3) Frontend 에서 Proxy 동작 확인

```bash
# 지금 접속한 서버가 Frontend 인지 확인한다
[root@frontend ~]# hostname
  > frontend.cloud.com
# ① Nginx(80번)를 거쳐 /api/health 를 요청한다
[root@frontend ~]# curl -s http://127.0.0.1/api/health; echo
```

> Backend 응답 JSON 이 나와야 함

```bash
# ② 응답 헤더를 확인한다
[root@frontend ~]# curl -s -o /dev/null -D - http://127.0.0.1/api/health | grep -iE "^(HTTP|server|content-type)"
```

> HTTP/1.1 200 OK, Server: nginx

```bash
# ③ 없는 /api/ 주소를 요청한다 → Backend 가 JSON 으로 404 응답
[root@frontend ~]# curl -s http://127.0.0.1/api/no-such-page; echo
  > {"detail":"Not Found"}
# ④ /api/ 없이 /health 를 요청한다 → Backend 로 가지 않음
[root@frontend ~]# curl -s -o /dev/null -w "HTTP %{http_code}\n" http://127.0.0.1/health
```

> Nginx 의 HTML 404 또는 화면 파일

```bash
# 방화벽에 https(443번) 허용을 추가한다
[root@frontend ~]# firewall-cmd --permanent --add-service=https
# 변경한 방화벽 규칙을 적용한다
[root@frontend ~]# firewall-cmd --reload
# 허용된 서비스를 확인한다
[root@frontend ~]# firewall-cmd --list-services
  > dhcpv6-client http https ssh
```

### 4) Windows 브라우저에서 확인

```bash
# 브라우저에서 접속해 확인한다
```

> Windows 브라우저 주소창에 http://10.10.0.231/api/health 를 입력한다

### 5) 실제 사용자 IP 기록 확인

```bash
# 서버와 위치를 확인한다
[root@backend ~]# hostname; cd /opt/tour-backend && pwd
  > backendserver.cloud.com
  > /opt/tour-backend
# /api/health 요청 기록 중 최근 5줄을 확인한다
[root@backend ~]# grep "/api/health" logs/app.log | tail -n 5
```

> 줄 맨 앞 IP 가 Nginx(10.10.56.100)가 아니라 실제 사용자 IP 인지 본다 (14-3 미들웨어가 X-Forwarded-For 맨 앞 값을 쓴다)

### 6) 검색 화면 연동 확인

```bash
# 서버가 바뀌었으니 위치를 확인한다
[root@frontend ~]# hostname; whoami; pwd
```

> 프롬프트가 Frontend 인지 확인

```bash
# 화면 파일이 있는 폴더(root)와 /api/ 전달 설정을 본다
[root@frontend ~]# grep -n "root\|location\|proxy_pass" /etc/nginx/conf.d/frontend.conf
# 화면 코드에서 검색 요청을 만드는 부분과 요청 이름을 찾는다
[root@frontend ~]# grep -rn "api/search\|api/places" /usr/share/nginx/html --include=*.js --include=*.html | head -20
[root@frontend ~]# grep -rnoE "(region|time|sido_code|sigungu_code|start_date|end_date|category|congestion|keyword)=" /usr/share/nginx/html --include=*.js --include=*.html | sort | uniq -c | head -30
```

> 폴더는 위 root 값으로 바꿔서 실행한다

> 화면이 보내는 이름이 11장 · 142쪽의 검색 조건 이름과 같은지 본다. 옛 이름 region · time 은 422로 거절된다 (13-4 ③)

## 17. DB1 Master → Slave 읽기 전환

- Backend 쪽 전환 코드는 DB1 33장 2)~5) · 46~49쪽 에 있습니다.
- .env 의 MARIADB_REPLICA_HOST 한 줄, config/settings.py 의 mariadb_replica_host,
db/mariadb.py 전문이 거기 있습니다.

### 1) 무엇을 하나

```text
일                      누가                  설명
데이터를 Slave 로 복사        MariaDB 복제 (DB1     DB1 32장 · 43쪽
                       서버)
일                      누가               설명
Master 가 죽으면 Slave     Backend          MariaDB 가 해 주지 않는다. Backend 가 Master 접속이 실패하
로 접속                                    면 Slave(.106)로 접속
Master 가 살면 다시 Mast    Backend          잠시 뒤 Master 를 다시 시도해서 살아 있으면 돌아감
er 로
Slave 가 받아야 하는 Bac     DB1 서버           Slave 에도 tour_reader 계정과 방화벽(3306 → .101) 필요
kend 접속
```

> 승격(Slave 를 Master 로 바꾸기)은 하지 않는다. 검색은 DB1 을 읽기만 한다

> Backend .env 의 DB1 주소는 10.10.56.102 숫자 한 줄이다. Slave 주소 .106 은 .env 의 MARIADB_REPLICA_HOST 한 줄로 둔다 (DB1 33장 3) · 46쪽)

### 2) 동작 확인 (2026-11-13 18:03~18:05 시험)

```bash
# Backend 로그에서 전환 줄을 찾는다
[root@backendserver ~]# journalctl -u tour-backend --since "2026-11-13 18:00" --until "2026-11-13 18:10" --no-pager | grep -i 'MariaDB'
  > 18:03:16 Master 접속 실패 → [MariaDB 전환] master → slave(.106)
  > 18:05:20 [MariaDB 전환] slave → master(.102)
```

> 실제 로그 형식은 DB1 33장 8) · 51쪽 : [MariaDB] Master(…) 접속 실패 / [MariaDB 전환] master→ slave (10.10.56.106) / slave → master (10.10.56.102)

```bash
# 전환 중에도 Backend 가 살아 있는지 (매초)
[root@backendserver ~]# while true; do curl -s -o /dev/null -w "$(date +%T) %{http_code}\n"http://127.0.0.1:8000/health; sleep 1; done
```

> 시험 동안 매초 200 이 유지되면 성공. Ctrl+C 로 멈춘다

### 3) 시험 전 DB1 복제 · 방화벽 확인

- SHOW SLAVE STATUS\G 의 Slave_IO_Running · Slave_SQL_Running · Seconds_Behind_Master 값
- 시험 행이 Slave 에 보였는지 (DB1 32장 5) · 45쪽)
- Slave 방화벽(3306 → .101)을 연 결과 (firewall-cmd --list-rich-rules)
