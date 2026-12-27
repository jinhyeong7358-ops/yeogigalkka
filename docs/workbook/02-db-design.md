# DB Design

> 5팀 공동 워크북(PDF)을 글자만 옮긴 문서. 내부 IP는 10.10.x.x로 바꿔 적었고, 비밀번호는 원본부터 자리표시로 적혀 있다. 캡처 그림은 넣지 않았다. PDF에서 옮기면서 표는 글자 표로, 아주 긴 줄은 이어 붙였다.

## 1. 요구사항 정의

- 아래는 프로젝트 주제와 화면 검색 조건에서 정리한 것입니다.
- 관광지와 축제를 한 화면에서 통합 검색한다.
- 검색 조건 : 지역(시도 필수 · 시군구 선택), 날짜 범위, 카테고리(전체 / 관광지 / 축제), 혼잡도(관광지만), 키워드.
- 정형 데이터(CSV)와 비정형 데이터(JSON)를 각각 수집 · 정제 · 저장하고 연계한다.

## 2. 개념적 데이터 모델링

- 엔티티는 아래와 같습니다.

```text
엔티티                                      무엇                              어느 DB
지역 (regions)                             시도 · 시군구 · 법정동 코드 5자            DB1
                                         리
관광지 (places)                             관광지 기본 정보                       DB1 · DB2 둘 다 (출처가 다
                                                                         름)
축제 (festivals)                           축제 기본 정보와 기간                    DB1 · DB2 둘 다
관광지 입장객 (place_visitors)                 관광지점별 월별 입장객                    DB1
축제 개최계획 · 방문객 (festival_visitor          문체부 지역축제 개최계획                   DB1
s)
관광지 시설 (place_facilities)                관광지의 시설 한 행 한 값                 DB1
관광지 혼잡도 (place_congestion)               날짜별 집중률 예측                      DB2
```

## 3. 논리적 데이터 모델링 (MariaDB)

- 관계는 FK 6개로 확인됩니다.

```text
FK 이름               자식 → 부모                                       비고
fk_places_region    places.region_id → regions.region_id
fk_festivals_regi   festivals.region_id → regions.region_id
on
fk_pv_region        place_visitors.region_id → regions.region_i
                    d
fk_fv_region        festival_visitors.region_id → regions.regio
                    n_id
fk_pv_place         place_visitors.place_id → places              NULL 허용. 이름 + 시군구로 연결된 157
                                                                  곳만
fk_pf_place         place_facilities → places                     관광지를 지우면 시설도 삭제
```

> regions 로 가는 FK 4개의 열 이름은 「4개 테이블에 region_id 추가 → FK」 라는 기록 문장에서 읽은것이다.

> FK 를 걸지 않은 것 : content_id (DB2 는 다른 서버라 FK 불가), 개최계획 ↔ 축제 (이름 표기가 달라 확실한 키가 없음).

## 4. 데이터 정규화

- 정규화 원칙 (DB1 23장 · 31쪽) : 이유 있는 것만 분리하고, 기존 칸은 지우지 않으며(Backend 쿼리보호), 다시 실행해도 되게 한다.

```text
무엇을 전                           후                                      이유
지역      4개 테이블마다 (시도, 시         regions 240행으로 모으고 각 테이블은              같은 지역 이름이 여러 곳에 따로
        군구) 글자가 반복              region_id 로 참조                         적혀 어긋나는 것을 막음
시설      한 칸에 주차장+화장실 처          place_facilities 에 한 행 한 값 (JSO        제1정규형 (한 칸에 한 값)
        럼 여러 값                  N_TABLE 로 + 기준 분리)
무엇을 전                              후                                  이유
지역        regions.bjd_code 에만      각 테이블에 sido_code · sigungu_code    반정규화. 조회 속도와 DB2 통합
코드        있음                       복사본 추가 (25장 · 32쪽)                 조회용
```

## 5. 물리적 데이터 모델링 (MariaDB)

- 아래는 regions 와 map_sido_name 의 CREATE 문입니다.

```bash
  > CREATE TABLE regions
  >   region_id INT AUTO_INCREMENT PRIMARY KEY
  >   sido       VARCHAR(50) NOT NULL
  >   sigungu    VARCHAR(50) NULL
  >   sigungu_k VARCHAR(50) AS (COALESCE(sigungu,'')) PERSISTENT
  >   bjd_code   CHAR(5) NULL
  >   UNIQUE KEY uk_region (sido, sigungu_k)
  >   UNIQUE KEY uk_bjd (bjd_code)
```

> sigungu_k = 시군구가 NULL 이어도 (시도, 시군구) 중복을 막으려고 만든 계산 열

```bash
  > CREATE TABLE map_sido_name
  >   raw_name VARCHAR(30) PRIMARY KEY
  >   std_name VARCHAR(30) NOT NULL
```

> 원본마다 다른 시도 이름을 공식 이름으로 바꾸는 대응표

- 정제 테이블 4개와 place_facilities 의 CREATE 문은 서버의 /root/tourdb_clean.sql ·
/root/tourdb_erd.sql 에 있습니다.

- 주요 열은 아래와 같습니다.

```text
테이블            건수     주요 열
places         860    name, sido, sigungu, src_raw_id, region_id, parking, capacity, manager_tel, nam
                      e_key, sido_code, sigungu_code
festivals      1,13   festival_id, name, sido, sigungu, start_date, end_date, lat, src_raw_id, region
               5      _id, name_key, sido_code, sigungu_code
place_visito 59,4     sido, region_id, place_id, content_id, name_key, sido_code, sigungu_code
rs           41
festival_vis 3,64     sido, region_id, name_key, sido_code, sigungu_code
itors        9
regions        240    위 CREATE 문
```

- 인덱스(25장 · 32쪽) : idx_code(sido_code, sigungu_code), idx_sigungu_key, idx_sigungu_date,idx_key_ym, idx_key_plan, FULLTEXT ft_description (places · festivals).

## 6. DBMS 선정과 근거

- 선정 근거는 두 가지입니다.
- 정형 데이터(CSV 표준데이터 · 통계)는 MariaDB, Open API 의 JSON 은 MongoDB 에 넣었다.
- 두 DB 는 FK 로 묶을 수 없어 지역 코드(sido_code · sigungu_code)와 비교용 이름(name_key)을 양쪽에 똑같이 두고 Backend 가 합친다.

## 7. MongoDB 문서 모델링

- 컬렉션 : 원본 raw_places · raw_festivals · raw_details · raw_congestion · raw_ldong_codes,정제 places · festivals · place_congestion, 기록 collect_logs.

```text
결정                                                     이유 (DB2 9-1 · 78쪽)
정제 컨렉션 이름을 DB1 과 같게                                    DB1 에 혼잡도를 더한 구성
_id = contentid 문자열                                    $merge 가 _id 기준이라 고유 인덱스를 따로 만들 필요
                                                       가 없음
날짜는 Date 형                                             기간 검색이 정확하고 빠르며 DB1 도 DATE
빈 값 "" 은 null                                          —
결정                                               이유 (DB2 9-1 · 78쪽)
지역은 공식 이름 + sido_code(2) · sigungu_code(5)       집중률 API 와 같은 체계이고 DB1 과 연결됨
혼잡도는 내장하지 않고 place_congestion 에 따로 두고 관광지 문서 안에 넣으면 이름이 안 맞는 2,597곳(35%)place_id 로 참조                         의 혼잡도가 버려짐
상세(raw_details)는 $lookup 으로 places · festival description · homepage · manager_tel 로 합침s 문서 안에 합침
```

- 필드 표 전체와 인덱스는 파트 4 「DB2 · MongoDB」 9장 · 78쪽 · 10장 · 88쪽에 있습니다.
