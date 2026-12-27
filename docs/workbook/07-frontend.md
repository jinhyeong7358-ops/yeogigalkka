# Frontend · Nginx + React

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

- React 18 + Vite 로 만든 화면을 Nginx 가 HTTPS 로 제공하고, /api 요청만 Backend 로 넘깁니다.
- 서비스 이름은 「여기갈까」.
- 기준: Rocky Linux 10.2.

## 0. 이 파트로 만드는 것

- Frontend 는 사용자가 브라우저로 들어오는 유일한 서버입니다.
- Nginx 가 80 으로 온 요청을 443(HTTPS)으로 넘기고, 화면 파일은 /var/www/html 에서 주고, /api/로 시작하는 요청만 Backend 로 넘깁니다.
- 3000 번은 Grafana 프록시입니다(파트 8 Monitoring 2-10 · 191쪽).
[사용자 PC 브라우저]

│ https://10.10.0.231

[frontend 10.10.0.231 · 10.10.56.100]

```text
   Nginx 80   → 443 으로 넘김 (301)
   Nginx 443 → /         : /var/www/html (React 빌드 결과)
              → /api/    : http://10.10.56.101:8000 (Backend) → DB1 · DB2
   Nginx 3000 → http://10.10.56.107:3000 (Grafana)
```

> 화면(React)은 DB 에 직접 붙지 않는다. 항상 /api/ 를 거친다.

> 모든 데이터는 /api/search 와 /api/places/{id} 두 API 만 쓴다 (1-10)

```text
서버         IP                                           여는 포트
frontend 외부 10.10.0.231 · 내부 10.10.56.100           80 (http) · 443 (https) · 3000 (Grafana 프록시)
backend    10.10.56.101                               8000 (Frontend 만)
```

```text
항목                          경로
웹 루트                        /var/www/html
Nginx 설정                    /etc/nginx/conf.d/frontend.conf (재배포 때 고치지 않음)
소스 폴더                       /root/tour-frontend
백업 폴더                       /root/backup (지우지 않음)
Windows 작업 경로               작업 PC 의 다운로드 폴더
```

## 1. Frontend 환경 구성과 설정

### 1) Nginx 설치 (1-1)

```bash
# 최신 Nginx 패키지를 받기 위해 EPEL 저장소를 먼저 설치
[root@frontend ~]# sudo dnf install -y epel-release
# Nginx 설치
[root@frontend ~]# sudo dnf install -y nginx
# 부팅 때 자동 실행 등록 + 지금 바로 시작
[root@frontend ~]# sudo systemctl enable --now nginx
# 방화벽에서 HTTP(80) 허용
[root@frontend ~]# sudo firewall-cmd --permanent --add-service=http
# 바뀐 방화벽 규칙 적용
[root@frontend ~]# sudo firewall-cmd --reload
```

> success 가 나오면 성공

```bash
# 화면 파일이 들어갈 폴더 만들기
[root@frontend ~]# sudo mkdir -p /var/www/html
```

### 2) Nginx 사이트 설정 (1-2)

```bash
# 사이트 설정 파일 만들기 (포트 · 루트 경로 · Backend 로 넘길 주소)
[root@frontend ~]# sudo vi /etc/nginx/conf.d/frontend.conf
  > server {
  >     listen 80;
  >    server_name 10.10.0.231;
  >
  >    return 301 https://$host$request_uri;
  > }
```

> 80 으로 오면 같은 주소의 https 로 다시 오라고 돌려보낸다

```bash
  > server {
  >     listen 443 ssl;
  >     server_name 10.10.0.231;
  >
  >     ssl_certificate /etc/nginx/ssl/nginx.crt;
  >     ssl_certificate_key /etc/nginx/ssl/nginx.key;
  >     include /etc/nginx/snippets/tour-common.conf;
  >
  >     root /var/www/html;
  >     index index.html index.htm;
  >
  >     location / {
  >         try_files $uri $uri/ /index.html;
  >     }
```

> 10.10.0.231 로 들어오면 /var/www/html 안의 파일을 보여 준다. 첫 화면은 index.html

> try_files = 주소에 맞는 파일이 없으면 index.html 을 준다 (React 가 화면 안에서 주소를 바꾸기때문)

```bash
  >     location /api/ {
  >         proxy_pass http://10.10.56.101:8000;
  >         proxy_set_header Host $host;
  >         proxy_set_header X-Real-IP $remote_addr;
  >         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  >         proxy_set_header X-Forwarded-Proto $scheme;
  >     }
  > }
```

> /api/ 로 시작하는 요청만 Backend(10.10.56.101:8000)로 넘긴다

> proxy_set_header = 원래 접속한 사람의 IP 와 주소를 Backend 에 같이 알려 준다

```bash
# 설정 문법 검사
[root@frontend ~]# sudo nginx -t
  > nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
  > nginx: configuration file /etc/nginx/nginx.conf test is successful
```

> 두 줄이 나오면 성공

### 3) Nginx 설정 백업 · 방화벽 정리 (1-3)

```bash
# 백업 폴더 만들기 (Nginx 가 읽지 않는 root 홈 아래)
[root@frontend ~]# mkdir -p /root/backup/nginx
# 원본 설정 파일 백업
[root@frontend ~]# cp -p /etc/nginx/conf.d/frontend.conf /root/backup/nginx/frontend.conf.orig
# 설정 문법 검사
[root@frontend ~]# nginx -t
# 바뀐 설정 적용
[root@frontend ~]# systemctl reload nginx
```

> reload = 접속을 끊지 않고 설정만 다시 읽는다

```bash
# 정상 실행 중인지 확인
[root@frontend ~]# systemctl is-active nginx
```

> active 가 나오면 성공

```bash
# 웹 관리 도구 cockpit(9090) 닫기
[root@frontend ~]# firewall-cmd --permanent --remove-service=cockpit
# 바뀐 방화벽 규칙 적용
[root@frontend ~]# firewall-cmd --reload
# 남은 서비스 확인
[root@frontend ~]# firewall-cmd --list-services
  > dhcpv6-client http ssh
# 방화벽에 https(443) 허용 추가
[root@frontend ~]# firewall-cmd --permanent --add-service=https
# 바뀐 방화벽 규칙 적용
[root@frontend ~]# firewall-cmd --reload
# 허용된 서비스 확인
[root@frontend ~]# firewall-cmd --list-services
  > dhcpv6-client http https ssh
```

> https 가 보이면 성공

### 4) SSL 인증서 발급 (1-4)

```bash
# 인증서와 개인키를 둘 폴더 만들기
[root@frontend ~]# sudo mkdir -p /etc/nginx/ssl
# 자체 서명(사설) 인증서를 365일짜리로 직접 만들기
[root@frontend ~]# sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  > -keyout /etc/nginx/ssl/nginx.key \
  > -out /etc/nginx/ssl/nginx.crt \
  > -subj "/C=KR/ST=Seoul/L=Seoul/O=Dev/CN=10.10.0.231"
```

> 여기의 > 는 명령이 다음 줄로 이어진다는 셸 표시다 (한 명령)

> 자체 서명이라 브라우저가 「안전하지 않음」 경고를 낸다. 공인 기관이 보증한 인증서가 아니기 때문

```bash
# 파일이 생겼는지 확인
[root@frontend ~]# ls -l /etc/nginx/ssl
```

> nginx.crt · nginx.key 가 보이면 성공

```bash
# 설정 문법 검사 후 다시 시작
[root@frontend ~]# sudo nginx -t
[root@frontend ~]# sudo systemctl restart nginx
# 방화벽 HTTP(80) · HTTPS(443) 허용
[root@frontend ~]# sudo firewall-cmd --permanent --add-service=http
[root@frontend ~]# sudo firewall-cmd --permanent --add-service=https
[root@frontend ~]# sudo firewall-cmd --reload
```

## 2. React 빌드와 배포

- 코드를 고칠 때마다 zip 전송 → 빌드 · 배포 → 확인을 같은 순서로 합니다 (1-16 작업 규칙).

### 1) Windows 에서 zip 보내기 (1-5)

```bash
# zip 이 있는 폴더로 이동 (Windows PowerShell)
PS C:\> cd <다운로드 폴더>
# 새 zip 이 있는지, 날짜와 크기가 맞는지 확인
PS <다운로드 폴더>> dir tour-frontend.zip
# 서버(frontend)의 /root/ 로 전송
PS <다운로드 폴더>> scp tour-frontend.zip root@10.10.0.231:/root/
```

> :/root/ 의 콜론을 빼면 서버로 가지 않는다 (같은 PC 에 파일 복사가 됨)

> 비밀번호를 물으면 직접 입력한다

### 2) 서버에서 풀고 빌드하고 배포 (1-6)

```bash
# zip 이 도착했는지 확인
[root@frontend ~]# ls -l /root/tour-frontend.zip
# 이전 소스 폴더 삭제 (옛 판이 섞이지 않게)
[root@frontend ~]# cd /root
[root@frontend ~]# rm -rf /root/tour-frontend
```

> /root/backup 은 지우지 않는다

```bash
# 압축 풀고 폴더 안으로
[root@frontend ~]# unzip -oq tour-frontend.zip
[root@frontend ~]# cd /root/tour-frontend
# 새 코드가 들어왔는지 확인
[root@frontend tour-frontend]# grep -c "kw-chips" src/styles.css
```

> 1 이상이면 정상, 0 이면 예전 zip 을 올린 것

```bash
# 필요한 패키지 설치
[root@frontend tour-frontend]# npm install
# 운영용 파일 만들기
[root@frontend tour-frontend]# npm run build
```

> dist 폴더가 생긴다

```bash
# 빌드 결과에 새 기능이 들어갔는지 확인
[root@frontend tour-frontend]# grep -l "kw-chips" dist/assets/*.css
```

> 파일 이름이 나오면 정상

```bash
# 이전 배포 파일을 모두 지우고 새 파일로 교체
[root@frontend tour-frontend]# rm -rf /var/www/html/*
[root@frontend tour-frontend]# cp -r dist/* /var/www/html/
# Nginx 설정 문법 검사 후 다시 읽기
[root@frontend tour-frontend]# nginx -t && systemctl reload nginx
```

> 설정 파일 자체는 고치지 않는다

### 3) 배포 확인 (1-7)

```bash
# 배포 파일에 새 코드가 있는지 확인
[root@frontend ~]# grep -c "여기갈까" /var/www/html/index.html
[root@frontend ~]# grep -l "kw-chips" /var/www/html/assets/*.css
[root@frontend ~]# grep -o "mini-gauge" /var/www/html/assets/*.css | head -1
[root@frontend ~]# grep -o "split-map" /var/www/html/assets/*.css | head -1
```

> 네 줄 모두 결과가 나오면 새 화면

```bash
# 화면 응답 (https, 자체 서명 인증서라 -k)
[root@frontend ~]# curl -k -s -o /dev/null -w "%{http_code}\n" https://localhost/
```

> 200 이면 정상

```bash
# /api 가 Backend 로 넘어가는지
[root@frontend ~]# curl -k -s "https://localhost/api/search?sido_code=11&size=1" | head -c 300
```

> JSON 이면 정상

```bash
# 오늘부터 30일 축제 데이터 확인
[root@frontend ~]# curl -k -s "https://localhost/api/search?category=festival&start_date=$(date +%F)&end_date=$(date -d '+30 days' +%F)&size=50" | head -c 600
# Backend 직접 연결 확인
[root@frontend ~]# curl -s -o /dev/null -w '%{http_code}\n' http://10.10.56.101:8000/docs
```

- 브라우저 확인 : https://10.10.0.231/calendar 에 들어가 지역을 고르면 달력이 나옵니다.
- 예전 화면이 보이면 Ctrl+Shift+R 로 새로고침합니다.
> 80 은 301 로 https 로 넘기므로, 확인은 https://localhost/ 에 -k 를 붙여 한다

### 4) 이전 판으로 되돌리기 (1-8)

```bash
# 백업 폴더 이름 확인
[root@frontend ~]# ls /root/backup
# 그 폴더의 내용을 다시 복원 (html_날짜 부분은 위에서 본 실제 이름으로)
[root@frontend ~]# rm -rf /var/www/html/* && cp -a /root/backup/html_날짜/. /var/www/html/ && restorecon -Rv /var/www/html
```

> restorecon = SELinux 라벨을 다시 붙인다. 안 하면 하얀 화면 · 403 이 날 수 있다

### 5) 자주 쓰는 명령어 (1-9)

```bash
# ── React 프로젝트 (tour-frontend 폴더에서) ──
# 패키지 설치
npm install
# 개발 서버 (http://localhost:5173)
npm run dev
# 운영 빌드
npm run build
# 빌드 결과 미리 보기
npm run preview
# Node 판 확인
node -v
# ── .env 설정 ──
  > VITE_USE_MOCK=true
```

> Backend 없이 가짜 데이터로 화면 확인 (운영 빌드는 false)

```bash
  > VITE_PAGE_SIZE=12
```

> 한 페이지 결과 수, 3의 배수

```bash
# ── Nginx 점검 ──
[root@frontend ~]# systemctl status nginx
[root@frontend ~]# nginx -t
[root@frontend ~]# systemctl reload nginx
[root@frontend ~]# tail -n 50 /var/log/nginx/error.log
[root@frontend ~]# ls -l /var/www/html/assets
```

## 3. 화면 기준

### 1) 화면별 기능 (1-10)

- 모든 데이터는 /api/search 와 /api/places/{id} 두 API 만 씁니다.
- 글씨체는 Noto Sans KR 하나로 통일하고, 디자인을 바꿀 때 기존 기능은 그대로 둡니다.

```text
화면     주소        기능                                                     레이아웃
홈      /         검색 카드, 오늘의 추천 한 곳, 최근 본 장소, 한적한 날, 내 일정 ·              히어로 + 벤토 그리드,
                 즐겨찾기 개수                                                진한 초록 배경
검색     /result   검색 조건 사이드바, 카드 목록, 지도 보기, 인기 키워드 칩, 공유, 페              사이드바, 카드 한 줄
결과     s         이지 넘김                                                  3개
상세     /place    사진, 날씨 카드, 혼잡도 게이지, 월별 방문자 차트, 운영 · 편의시설,              풀블리드 + Z 패턴
       s/{id}    지도 · 길찾기, 비슷한 곳 4곳, 즐겨찾기 · 일정 · 공유
한적     /calend   30일 달력, 요약 칸 4개, 추천 여행 구간, 요일별 혼잡 경향                   대시보드
한 날    ar
내 일    /plan     날짜별 묶음, 순서 변경 · 삭제, 일정 지도, 이미지 저장, PDF 인쇄              —
정
즐겨     /favori   하트로 담은 장소 목록                                           —
찾기     tes
```

### 2) 혼잡도 · 한적한 날 기준 (1-11)

- 혼잡도 단계는 Backend 가 주는 level 값을 그대로 쓰고, Frontend 는 색과 글자만 입힙니다.

```text
Backend level                                 화면 글자                         색
low                                           한산                            초록
Backend level                                   화면 글자                  색
medium                                          보통                     노랑
high                                            혼잡                     빨강
없음                                              정보 없음                  회색
```

- 혼잡도는 관광지에만 표시, 축제는 지난해 방문자 수 표시
- 근거 표시 : forecast 예측 / last_year 작년 기준 / past_year 실제
- 예측값은 가장 붐비는 날을 100 으로 본 값이며 오늘부터 30일까지 제공
- 상세 혼잡도는 검색한 기간 기준, 목록에서 넘어온 값 우선
- 검색 조건 혼잡도 : 상관없음 / 여유 congestion=low / 보통 congestion=medium
- 정렬 : 기본 / 날짜순 / 한산한 순 / 붐비는 순, 주소에는 저장하지 않음
- 혼잡도 게이지 : 막대 길이 = rate 0~100, 막대 색 = level, rate 가 없으면 해당 단계 칸만 강조
- 한적한 날 달력은 오늘부터 30일을 하루씩 조회해, 고른 지역 관광지 최대 50곳으로 날짜 점수를 만듭니다.
> 점수 = (한산 수 + 보통 수 × 0.5) ÷ 혼잡도 정보가 있는 장소 수 × 100

```text
점수                                     달력 글자            색    상수
55 이상                                  여유               초록   GOOD = 55
30 이상 55 미만                            보통               노랑   OK = 30
30 미만                                  혼잡               빨강   —
정보 없음                                  빈칸               회색   —
```

- 기준값은 QuietCalendarPage.jsx 의 GOOD, OK 상수에서 바꾼다
- 달력 칸에는 날짜와 여유 · 보통 · 혼잡만 표시, 점수 상위 3일은 진한 테두리(동점이면 빠른 날짜)
- 요약 칸 : 가장 한적한 날 / 여유로운 날 수 / 붐비는 날 수 / 살펴본 기간
- 결과는 sessionStorage 에 저장해 같은 지역은 다시 조회하지 않음
- 추천 여행 구간 : 연속 3일 · 2일 구간 평균 점수 비교, 3일 구간 +10점, 겹치지 않는 상위 3개
- 요일별 혼잡 경향 : 30일 점수를 요일별로 평균, 상위 1/3 빨강 · 중간 노랑 · 하위 1/3 초록

### 3) 날씨 · 지도 기준 (1-12)

```text
날씨 항목           기준
조회              Open-Meteo 를 접속자 브라우저에서 직접 호출, 키 없음
예보 범위           오늘부터 15일 뒤까지
상세 날씨 카         여행 시작일부터 최대 3일, 날짜가 없으면 오늘
드
안내 문구           예보 범위 밖이면 오늘 날씨로 대체, 좌표 없음 · 접속 실패 · 불러오는 중은 각각 문구 표시
비 예보            이슬비 · 비 · 소나기 · 눈 · 뇌우 코드 또는 강수확률 60% 이상
실내 우선           시작일부터 3일 안에 비 예보가 있으면 기본 정렬에서 실내 장소를 먼저 표시
실내 판단           이름 · 키워드에 박물관, 미술관, 전시, 아쿠아리움, 과학관, 공연장, 온천, 쇼핑 등이 들어가면
                실내
```

```text
지도 항목            기준
지도 바탕            OpenStreetMap, 키 없음
지도 보기            최대 50곳, 좌표 없는 장소는 제외
핀 색              한산 초록 / 보통 노랑 / 혼잡 빨강 / 정보 없음 회색 / 축제 따로
핀 누르기            말풍선 → 자세히 보기로 상세 이동
확대 · 축소          마우스 휠, +/− 버튼, 드래그 이동, 확대 단계 3~18
처음 화면            모든 핀이 보이도록 자동 맞춤
길찾기              네이버지도 · 카카오맵 · 구글지도, 좌표가 없으면 주소 검색
```

### 4) 검색 결과 화면 기준 (1-13)

```text
항목          기준
카드 배치       한 줄 3개, 1100px 미만 2개, 640px 미만 1개
페이지 크기      12곳, VITE_PAGE_SIZE 로 변경
카드 구성       사진, 종류 배지, 날씨, 이름, 지역, 운영 정보, 미니 게이지, 키워드 3개, 혼잡도 칩, 즐겨찾
            기 · 일정 버튼
카드 날씨       좌표를 소수 첫째 자리로 묶어 1번만 요청, 실패하면 해당 카드만 생략
인기 키워드 칩    현재 페이지 키워드 상위 8개, 누르면 keyword 조건 적용
검색 조건 칸 너 220~420px, 기본 260px, 더블클릭 초기화, sideW 에 저장
비
```

```text
보기          주소               설명
목록          기본               카드 한 줄 3개
지도와 함께      view=split       왼쪽 카드, 오른쪽 지도, 카드에 마우스를 올리면 핀 강조
지도          view=map         지도만 크게, 최대 50곳
```

### 5) 브라우저 기록 규칙 (1-14)

- 모든 기록은 접속한 브라우저에만 저장되고 서버에는 남지 않습니다.

```text
기록          저장 위치                    규칙
최근 본 장소     localStorage recent      최신 순 최대 10곳, 다시 보면 맨 앞으로, 혼잡도는 저장하지 않음
즐겨찾기        localStorage favorites   하트를 누른 장소, 다른 탭과 자동 동기화
내 일정        localStorage plan        담은 장소와 날짜, 저장 순서가 방문 순서
한적한 날 결과    sessionStorage quiet2    탭을 닫기 전까지 재사용
검색 조건       주소 URL                   새로고침 · 뒤로가기에서 유지, 정렬은 제외
공유 버튼       클립보드                     현재 주소 복사
```

- 상세에서 뒤로가기는 들어온 화면으로 이동
- 오늘의 추천 한 곳은 오늘 열리는 축제 중 하나, 하루 동안 같은 축제 표시
- 비슷한 곳은 같은 종류 안에서 공통 키워드와 소개글 낱말 점수가 높은 4곳
- 언어는 한국어만, 여행 기간은 선택 입력, 한적한 날 달력은 지역을 골라야 표시

### 6) 기능 전체 목록 (1-15)

```text
구분     기능
검색     지역, 시 · 군 · 구, 여행 기간, 유형, 혼잡도, 키워드, 추천 키워드 칩, 한적한 날 찾아보기
결과     조건 사이드바, 정렬 4종, 실내 위주, 비 예보 때 실내 우선, 카드 3개씩, 인기 키워드 칩, 보기 3종,
       너비 조절, 페이지 넘김, 링크 복사
지도     OpenStreetMap 핀 지도, 휠 확대, 핀 색 = 혼잡도, 말풍선 → 상세
상세     사진, 날씨 카드, 혼잡도 게이지, 월별 방문자 차트, 운영 · 편의시설, 길찾기, 비슷한 곳 4곳, 즐겨찾
       기 · 일정 · 공유
한적한    30일 달력, 요약 칸 4개, 추천 여행 구간, 요일별 혼잡 경향, 방향키 이동
날
내 일정 날짜별 묶음, 순서 변경 · 삭제, 일정 지도, 이미지 저장, PDF 인쇄
홈      오늘의 추천 한 곳, 최근 본 장소, 한적한 날 · 내 일정 · 즐겨찾기 칸
공통     한국어, 반응형, 키보드 · 스크린리더 접근성
```

## 4. 결정 사항 · 작업 규칙 (1-16)

```text
요청                   반영 내용
화면 배치 다듬기            홈 히어로 + 벤토, 결과 사이드바, 상세 풀블리드 + Z 패턴, 한적한 날 대시보드
비슷한 곳 기준             지역이 아니라 종류 · 키워드 · 소개글 기준
요청                   반영 내용
첫 화면 배경              사진 대신 진한 초록
검색창 정리               검색 카드 정리, 키워드 칸과 추천 키워드 칩 추가
결과 화면 조건 변경          왼쪽 사이드바에서 조건 변경
카드 배치                모두 한 줄 3개로 통일
달력 표시                여유 · 보통 · 혼잡 글자만 표시
선택한 날 기능 대체          추천 여행 구간, 요일별 혼잡 경향
상세 혼잡도 · 날씨          혼잡도 게이지, 날씨 카드 최대 3일
사이드바 너비              선을 끌어 조절, 더블클릭 초기화
주소 클릭                네이버 · 카카오 · 구글 지도 검색
이름 · 글씨체             여기갈까, Noto Sans KR
카드 정보 · 보기 방식        미니 게이지, 날씨, 키워드, 인기 키워드 칩, 지도와 함께 보기
```

- frontend.conf 는 재배포 때 고치지 않는다
- /root/backup 은 지우지 않는다
- 코드를 고칠 때마다 zip 전송부터 빌드 · 배포 · 확인까지 같은 순서로 진행
- 화면을 크게 바꿀 때는 예상도를 먼저 확인
- Backend 협의 필요 : 혼잡도 수치 경계, rate 제공 여부, 실시간 인기 집계 API

## 5. 문제 해결 (1-17)

```text
증상                           원인                            조치
배포해도 화면이 그대로                 브라우저 캐시 또는 예전 zip             Ctrl+Shift+R, 2장 2) · 177쪽 grep
                                                           결과 확인
grep -c 결과가 0                예전 zip 을 전송                   dir 로 날짜 · 크기 확인 후 다시 전송
cannot find or open tour-front 다른 서버 접속, zip 없음, scp 콜     hostname 과 zip 위치 확인 후 다시 전
end.zip                        론 누락                        송
날씨가 안 보임                     예보 범위 밖, 좌표 없음, 인터넷           15일 이내 날짜 선택, 접속 PC 인터넷
                             연결 문제                         확인
지도가 회색                       OpenStreetMap 접속 불가           접속 PC 인터넷 확인
달력이 비어 있음                    지역 미선택                        지역 선택
날짜 칸이 정보 없음                  그날 혼잡도 정보가 있는 관광지 없           정상, 시 · 군 · 구 범위를 넓히면 줄어
                             음                             듦
nginx -t 실패                  설정 문법 오류                      frontend.conf 는 고치지 말고 오류 메
                                                           시지 확인
사진이 안 보임                     사진 URL 없음 또는 외부 이미지 접         기본 일러스트로 대체, 오류 아님
                             속 불가
```

```bash
# ── 날씨가 안 보일 때 ──
# 접속 PC PowerShell 에서 날씨 서버 접속 확인
PS C:\> curl.exe -s "https://api.open-meteo.com/v1/forecast?latitude=35.8&longitude=127.1&daily=weather_code&timezone=Asia%2FSeoul&forecast_days=1"
```

> JSON 이면 정상

```bash
# Nginx 에 외부 접속 제한 CSP 설정이 있는지 확인
[root@frontend ~]# grep -rn "Content-Security-Policy" /etc/nginx/
# ── zip 을 찾을 수 없을 때 ──
# 접속한 서버 확인 (10.10.0.231 이어야 함)
[root@frontend ~]# hostname
[root@frontend ~]# ip -4 addr | grep inet
# zip 위치 확인
[root@frontend ~]# ls -l /root/*.zip
[root@frontend ~]# find / -name "tour-frontend.zip" 2>/dev/null
```

