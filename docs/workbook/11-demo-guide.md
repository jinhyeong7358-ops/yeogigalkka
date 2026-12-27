# 시연 가이드

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

## 1. 시연 전 확인

```bash
# 화면 응답 확인 (https, 자체 서명 인증서라 -k)
[root@frontend ~]# curl -k -s -o /dev/null -w "%{http_code}\n" https://localhost/
```

> 200 이면 정상

```bash
# /api 가 Backend 로 넘어가는지 확인
[root@frontend ~]# curl -k -s "https://localhost/api/search?sido_code=11&size=1" | head -c 300
```

> JSON 이 나오면 정상

```bash
# 오늘부터 30일 안의 축제 데이터가 있는지 확인
[root@frontend ~]# curl -k -s "https://localhost/api/search?category=festival&start_date=$(date +%F)&end_date=$(date -d '+30 days' +%F)&size=50" | head -c 600
```

> 비어 있으면 홈의 「오늘의 추천」이 안 나온다 (정상 동작)

```bash
# Backend 가 살아 있는지 확인
[root@frontend ~]# curl -s -o /dev/null -w '%{http_code}\n' http://10.10.56.101:8000/docs
```

> 응답이 없으면 Backend VM 이 꺼져 있거나 Nginx 전달 설정 문제

```bash
# Grafana 가 프록시로 열리는지 확인
[root@frontend ~]# curl -I http://10.10.0.231:3000/login
```

> 200 이면 정상 (파트 8 2-14)

```bash
# DB1 복제가 살아 있는지 (106 에서)
[root@dbserver1backup ~]# mariadb -e "SHOW SLAVE STATUS\G" | grep -E 'Slave_IO_Running|Slave_SQL_Running|Seconds_Behind_Master'
```

> Yes · Yes · 0

## 2. 검색 조건 (화면 입력 → /api/search)

```text
화면 입력     보내는 값                  기준
지역        sido_code              필수. 고르지 않으면 검색 안 됨 (전남광주통합특별시 = 12)
시·군·구     sigungu_code           선택. 「전체」면 안 보냄
날짜        start_date, end_date   선택. 안 고르면 지역만으로 검색. 범위 2000~2100년
카테고리      category               all(전체) / place(관광지) / festival(축제)
혼잡도       congestion             any(상관없음) / low(한산만) / medium(보통까지). 관광지에만 적용
키워드       keyword                선택
페이지       page, size             목록 12개(기본), 지도 보기 50개, size 는 1~50 만 허용
```

- 규격에 없는 파라미터(time, lang 등)를 보내면 Backend 가 422 를 돌려줍니다.

## 3. 혼잡도 표시 기준

```text
경우             화면 표시                      근거
관광지 + level    한산(초록) / 보통(노랑) / 혼        Backend 가 계산한 level 그대로. 경계는 Backend 기준(약 4
있음             잡(빨강)                      0 · 70)
관광지 + level    정보 없음(회색)                  데이터 없음
없음
축제             「혼잡도 정보 없음 · 전년 방문         축제는 혼잡도 데이터가 없는 것이 정상
               객 N명」
근거 문구          예측 / ○년 ○월 기준 / ○년 ○       basis 값(forecast, last_year, past_year). 예측은 오늘부
               월 실제                       터 30일 이내만
```

## 4. 화면이 안 보일 때

```text
안 보이는 것                  가장 흔한 이유
오늘의 추천 축제                오늘 · 30일 안 축제 데이터 없음, 또는 화면 폭 1100px 이하
안 보이는 것                    가장 흔한 이유
홈 배경 사진                    해당 기간 축제 사진 부족 → 색번짐만 보임 (정상)
날씨 줄                       예보 범위(15일) 밖, 좌표 없음, 또는 브라우저가 인터넷 불가
비 안내 · 실내 배지               날짜를 안 고름, 지도 보기, 정렬이 기본이 아님, 맑은 날
달력의 색                      해당 날 관광지의 혼잡도 데이터가 없으면 정보 없음(회색)
```

## 5. 문제가 생겼을 때 점검표

```text
증상                    확인 명령                     원인과 조치
배포했는데 옛 화면            grep -l "quiet2:" dist/   아무것도 안 나오면 옛 소스로 빌드됨 → 소스 폴더 지우고 새
                      assets/*.js               로 unzip → 재빌드. 브라우저는 Ctrl+Shift+R
하얀 화면 / 403           restorecon -Rv /var/ww    SELinux 라벨 문제. 복사 후 반드시 실행
                      w/html
검색이 안 되고 가짜           .env 의 VITE_USE_MOCK      true 이면 가짜 데이터. false(기본)로 두고 다시 빌드
데이터처럼 보임
검색이 422               브라우저 개발자도구 네트             옛 파라미터(region, time 등)를 보내는 옛 빌드
                      워크의 요청 주소
/api 가 502 / 504      curl http://10.10.56.   Backend VM 이 꺼져 있거나 Nginx 전달 설정 문제
                      101:8000/docs
날씨 안 나옴               브라우저 네트워크에서 ap            인터넷 단절 또는 예보 15일 밖 날짜
                      i.open-meteo.com
달력 로딩이 오래 걸           브라우저 네트워크의 /ap            지역당 30번 호출이 정상
림                     i/search 개수
npm install 실패        curl -I https://registr   패키지 저장소 접속 불가. 네트워크 점검
                      y.npmjs.org
```

## 6. DB1 장애 전환 시연

- 순서와 기대 화면은 파트 3 DB1 33장 2) · 46쪽 표와 같습니다.

```text
단계         어디    명령                        보여 줄 것
           서
① 평소       106   SHOW SLAVE STATUS\G       IO · SQL 모두 Yes
② Master   DB1   systemctl stop mariadb    106 : Slave_IO_Running: Connecting / Backend 로그 「master
장애                                         → slave(.106)」 / 화면 검색 계속 됨
③ Master   DB1   systemctl start mariadb   106 : 10초 안에 IO Yes, 지연 0 / Backend 로그 「slave → mast
복구                                         er(.102)」
④ 데이터      둘     SELECT COUNT(*) FROM to   두 서버 같은 숫자
일치         다     urdb.places;
```

> 시연 전에 keepalived 가 두 서버 모두 꺼져 있는지 본다 (DB1 33장 1) · 46쪽). 켜져 있으면 .106이 승격된다

> 시연 중 부하(아래 7)를 같이 걸면 「Master 가 죽어도 실패가 처음 몇 건뿐」인 것을 보여 줄 수 있다

## 7. 부하테스트 시연

```bash
# 다른 SSH 창에서 uvicorn CPU 를 띄워 둔다
[root@backendserver ~]# top -d 5 -p $(pgrep -f uvicorn | head -n1)
# 발표용 짧은 판 (단계당 30초)
[root@backendserver ~]# cd /root/loadtest
[root@backendserver loadtest]# ./demo.sh all short
```

> 스트레스 4단계 2분 → 60초 쉼 → 스파이크 3단계 1분 30초. 끝에 Grafana 시간 범위가 찍힌다

> 수집 00:10 · 12:10, 백업 03:30 근처는 피한다

## 8. Grafana 시연

- 1. 브라우저에서 http://10.10.0.231:3000 → 로그인 없이 홈
- 2. 노드 대시보드 → 서버 목록에 frontend · backend · db1 · db2
- 3. 부하테스트 시간 범위를 넣고 CPU 그래프에서 가장 먼저 꽉 차는 서버를 보인다
- 4. Explore → Loki → {hostname="frontend"} 로 최근 로그
> .104 · .105 · .106 · .107 은 Alloy 가 없거나 꺼져 있어 대시보드에 안 나온다. 정상이다

212

