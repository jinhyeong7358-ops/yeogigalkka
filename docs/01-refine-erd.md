# 01 · 정제와 ERD 정규화

팀 워크북의 DB1 · MariaDB 파트에서 옮긴 작업 기록입니다. `#` 줄은 바로 아래 명령이 하는 일, 인용 줄은 성공 기준과 이유입니다. IP는 실제 값이 아니고 비밀번호는 `<자리표시>`입니다. PDF에서 옮겨서 줄바꿈이 어색한 곳이 있습니다.

## 정제 실행 (raw → 정제 테이블 4개)

### 정제 SQL 실행 + 에러 해결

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
  > SET collation_connection = (SELECT DEFAULT_COLLATION_NAME FROM information_schema.SCHEMA
  TA WHERE SCHEMA_NAME='tourdb');
```

- 정제 내용 요약:
- 공통 함수: 빈칸 → NULL, '1,052,382' → 숫자, 날짜 통일, 시도 정식 이름(sido_map)
- 관광지 897 → 860 (옛/새 행정구역 이름 중복 37건 → 기준일 최신만)
- 축제 종료일 2024 이후 1,209 → 취소 3 · 관광공사 겹침 48 제거
- 입장객 가로 30개월 → 월별 1행으로 펼침 (내국인/외국인/합계 3행 → 1행)
- 개최계획 연도별 양식 → 한 테이블, 유형 75종 → 5종
- 모든 정제 행에 src_raw_id(원본 행 번호) → 추적 가능

### 확인 결과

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

## 축제 중복 추가 제거

### 중복 발견

- 정제 SQL 의 확인 쿼리에 축제 중복 검사가 빠져 있어 따로 검사했습니다.

```bash
# 이름(회차 뗀 것)과 시작일이 같은 축제 묶음을 찾는다
MariaDB [tourdb]> SELECT f_strip_round(name) n, start_date, COUNT(*) c FROM festivals GROUPBY n, start_date HAVING c > 1;
  > 23묶음이 남아 있다
```

> 원인: 지자체끼리 중복 등록 (전라남도 + 전남광주통합특별시, 시 + 구 · 군)
> 정제 규칙은 「관광공사 vs 지자체」 겹침만 지웠다

### 미리 보기 + 삭제

```bash
# 지울 행을 fest_dup_del 표에 먼저 모은다 (삭제 근거로 보관)
MariaDB [tourdb]> CREATE TABLE fest_dup_del AS
    -> SELECT f.festival_id, f.name, f.sido, f.sigungu, f.start_date, r.`제공기관명` prov, r.`데이터기준일자` bdate
    -> FROM (SELECT f.festival_id, ROW_NUMBER() OVER (PARTITION BY f_strip_round(f.name), f.start_date, COALESCE(f.sigungu,'')
    ->         ORDER BY (f.lat IS NULL), r.`데이터기준일자` DESC, f.festival_id DESC) rn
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

### 정제 SQL 에 반영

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

## ERD 정규화 + FK

### ERD SQL (/root/tourdb_erd.sql)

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
- ③ place_facilities(시설): '주차장+화장실' 처럼 한 칸에 여러 값 → 한 행 한 값 (제1정규형). JSON_TABLE 로 '+' 기준으로 나눕니다. FK fk_pf_place (관광지를 지우면 시설도 삭제)
- FK 를 걸지 않은 것: content_id (DB2 는 다른 서버) / 개최계획 ↔ 축제 (이름 표기가 달라 확실한 키 없음)

### 실행 + 검증

```bash
# ERD SQL 을 실행하고 결과를 파일로도 저장한다
[root@dbserver1 ~]# mariadb -t tourdb < /root/tourdb_erd.sql 2>&1 | tee /data/csv/.work/erd_result.txt
  > no_region 4개 테이블 모두 0 / 입장객↔관광지 연결 157곳
  > 시설 편익 849곳 · 볼거리 358 · 즐길거리 204 · 숙박 182 · 편의 179
  > FK 6개 (fk_festivals_region, fk_fv_region, fk_places_region, fk_pf_place, fk_pv_place, f
  k_pv_region)
```

> no_region 이 모두 0 이고 FK 가 6개면 성공
> 연결이 157곳뿐인 이유: 관광지 표준데이터와 입장객 통계는 다른 기관 자료라 이름 표기가 다르다

