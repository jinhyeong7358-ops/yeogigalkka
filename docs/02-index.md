# 02 · 인덱스 성능 비교

팀 워크북의 DB1 · MariaDB 파트에서 옮긴 작업 기록입니다. `#` 줄은 바로 아래 명령이 하는 일, 인용 줄은 성공 기준과 이유입니다. IP는 실제 값이 아니고 비밀번호는 `<자리표시>`입니다. PDF에서 옮겨서 줄바꿈이 어색한 곳이 있습니다.

## 인덱스 성능 비교

- 같은 조건의 쿼리를 인덱스 없이 / 인덱스를 써서 실행해 차이를 숫자로 확인합니다.

### 테스트 데이터 10만 건 준비

```bash
# 샘플 로그를 95,000건 더 만들어 10만 건으로 늘린다
MariaDB [tourdb]> CALL gen_sample_search_logs(95000);
MariaDB [tourdb]> SELECT COUNT(*) FROM search_logs;
```

> 5,000건으로는 차이가 안 보인다

### 인덱스 없이 vs 인덱스 사용

- 비교 조건은 「강원(32)을 11/14~11/30 에 가려고 검색한 건수」입니다.

```bash
# [인덱스 없이] IGNORE INDEX 로 일부러 인덱스를 무시하고 실행 계획을 본다
MariaDB [tourdb]> EXPLAIN SELECT COUNT(*) FROM search_logs IGNORE INDEX (idx_area_travel)
    WHERE area_code = '32' AND travel_date_from BETWEEN '2026-11-14' AND '2026-11-30';
# [인덱스 없이] 같은 쿼리를 실제로 실행한다
MariaDB [tourdb]> SELECT COUNT(*) FROM search_logs IGNORE INDEX (idx_area_travel)
    WHERE area_code = '32' AND travel_date_from BETWEEN '2026-11-14' AND '2026-11-30';
```

> 결과: type ALL / key NULL / rows 99,638 / 0.055초

```bash
# [인덱스 사용] 복합 인덱스 idx_area_travel (area_code, travel_date_from) 로 실행 계획을 본다
MariaDB [tourdb]> EXPLAIN SELECT COUNT(*) FROM search_logs
    WHERE area_code = '32' AND travel_date_from BETWEEN '2026-11-14' AND '2026-11-30';
# [인덱스 사용] 같은 쿼리를 실제로 실행한다
MariaDB [tourdb]> SELECT COUNT(*) FROM search_logs
    WHERE area_code = '32' AND travel_date_from BETWEEN '2026-11-14' AND '2026-11-30';
```

> 결과: type range / key idx_area_travel / rows 4,048 / 0.006초
> Using index : 테이블을 읽지 않고 인덱스만으로 답을 낸다 (커버링 인덱스)
> 정리: 검사 행 약 25배 감소, 실행 시간 약 9배 단축, 결과(4048)는 동일

