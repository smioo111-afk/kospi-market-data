# kospi-market-data

한국장·미국장 마감 데이터 (kospi-analyzer `market_daily` 테이블의 JSON 사본).
수집 잡이 끝날 때마다 자동으로 commit·push된다. 사람이 직접 고치지 않는다.

> 이 README는 kospi-analyzer `exporters/market_json.py:render_readme()`가 스키마
> 상수에서 생성해 데이터와 같은 커밋으로 push한다. 직접 고쳐도 다음 실행에서 덮어써진다.

## 주의 (먼저 읽기)

- **FRED는 구조적으로 미국 1거래일 지연, 당일 방향은 HYG/LQD/IEF.**
  FRED는 관측일 D 값을 D+1 미국 영업일 오전(9:15 CST 전후)에 공표한다. 그래서
  `fred_*` 최신 관측일은 보통 직전 미국 거래일보다 하루 이전이다.
  latest.json `stale`은 lag ≥ 2 거래일일 때만 true (lag 1은 정상).
  단 `fred_usd_broad`(DTWEXBGS)는 주 1회 공표라 lag ≥ 7일 때만 true.
  history.json에서는 bool 대신 `credit_data_lag_sessions`(정수)로 지연 거래일 수를 준다.
  당일 신용·금리 방향은 `us_hyg_*`(HY), `us_lqd_*`(IG), `us_ief_*`(7-10년 국채)로 본다.
- **`usdkrw_final_0200` ≠ `usdkrw_1530`.**
  `usdkrw_final_0200`은 야간장 포함 최종 종가(익일 02:00), `usdkrw_1530`은 15:30 종가(ECOS).
  `usdkrw_final_0200`은 당일 행이 없다 (야간장 진행 중). 직전 거래일부터 확정치만 있다.
- **`fred_usd_broad` ≠ DXY.**
  FRED DTWEXBGS(Nominal Broad U.S. Dollar Index, 2006-01=100)다. ICE 달러인덱스(DXY)가 아니다.
  DXY는 수집하지 않는다 (KIS 해외지수 마스터에 코드 없음).
- **`frgn_futures_net_all_*`: 검증 미완료.**
  외국인 KOSPI200 선물 순매수, 전 월물 합산. 미니선물 포함 여부 미확인.
- **`credit_proxy_hyg_minus_ief_pp`는 스프레드가 아니다.** ETF 가격 등락률 차이(%p)다.

## 파일 구조

```
README.md                   이 문서 (코드에서 생성)
latest.json                 최근 10거래일 (브리핑이 매일 읽는 고정 파일)
history.json                한국 거래일별 핵심 지표 누적 (최근 120거래일)
archive/kr/YYYY-MM-DD.json  한국 거래일 하루치
archive/us/YYYY-MM-DD.json  미국 거래일 하루치 (KIS 지수·종목 + 그 관측일의 FRED 값)
```

raw URL: `https://raw.githubusercontent.com/<owner>/kospi-market-data/main/latest.json`

### latest.json

```jsonc
{
  "schema_version": 1,
  "generated_at": "2026-12-08T16:50:12+09:00",   // KST
  "generated_by": "market_snapshot_1650",          // 실행 잡 id (manual = 수동)
  "kr": { "<한국 거래일>": { "<metric>": {
      "value": 2612.34,          // DB 원본 그대로, 못 받으면 null (키는 남김)
      "unit": "pt",              // 원본 단위 (환산 없음)
      "source": "KIS",           // KIS / ECOS / FRED
      "tr_code": "FHPUP02120000/0001",
      "collected_at": "...",     // 관측 시각 (KST, 응답에 시각 필드가 없어 수집 시각)
      "is_final": false,         // 당일 값 false, 다음 거래일 재수집으로 확정되면 true
      "revised_from": null       // 확정치 재수집으로 바뀌기 전 값
  } } },
  "us": { "<미국 거래일>": { ...같은 구조 } },
  "fred": { "<metric>": {
      "latest_obs_date": "2026-12-04",   // 값이 있는 최신 관측일
      "lag_trading_days": 1,             // (관측일, 기준 미국 거래일] 구간의 미국 거래일 수
      "lag_lower_bound": false,          // true면 거래일 목록이 짧아 lag은 하한값
      "stale": false,                    // lag ≥ 2
      "obs": [ { "date": "...", "value": 4.11, "is_final": false }, ... ]  // 최근 10개
  } },
  "runs": {
      "kr_last": { "at", "job", "trade_date", "succeeded_count", "failed_metrics" },
      "us_last": { "at", "job", "ref_date", "holiday", "succeeded_count",
                   "failed_metrics", "us_calendar" }
  }
}
```

- `kr`·`us`는 최근 10거래일, 최신 날짜가 먼저.
- 지수 일봉은 2024-12부터 DB에 있다 (2026-12-12 백필, ECOS 802Y001 종가·거래대금 대조).
  latest.json `kr`에는 최근 10거래일만 나간다.

#### `technicals` (지수 지표, export 때 DB 일봉으로 계산)

```jsonc
"technicals": {
  "as_of": "2026-12-11",                 // KOSPI 종가가 있는 최신 거래일
  "kospi": {                              // kosdaq·k200(KOSPI200 지수)도 같은 구조
    "date": "2026-12-11", "close": 5064.32, "n_days": 490,   // 계산에 쓴 거래일 수
    "ma20": …, "ma60": …, "ma120": …,    // 종가 단순이동평균
    "low20": …, "high20": …, "low60": …, "high60": …,   // 최근 n거래일 저가 최저·고가 최고 (당일 포함)
    "rsi14": …,                          // 와일더 평활
    "macd": …, "macd_signal": …, "macd_hist": …,       // 12·26·9, EMA 시작값 = 단순평균
    "bb_upper": …, "bb_mid": …, "bb_lower": …, "bb_pct_b": …,   // 20일 ± 2×모표준편차
    "tr_pbmn": …, "tr_pbmn_ratio20": …,  // 당일 거래대금 ÷ 직전 20거래일 평균
    "cb_next_session": {                  // 다음 거래일 서킷브레이커 가격 (kospi·kosdaq만)
      "base_close": 5064.32, "l1_minus8": …, "l2_minus15": …, "l3_minus20": … }
  }
}
```

- 값이 모자라면 null. 가격·지표 소수 2자리, `bb_pct_b`·`tr_pbmn_ratio20` 3자리.
- **`tr_pbmn_ratio20`의 당일 거래대금은 잠정치**다. 다음 날 재수집에서 보통 4~6% 올라
  수정되므로, 당일 비율은 약 5% 낮게 나온다 (history 직전 레코드는 다음 날 갱신).
- 서킷브레이커: 지수가 기준가(전일 종가) 대비 8%·15%·20% 이상 하락해 1분간 지속되면
  1·2·3단계 발동. KRX 운영 규칙(발동 시각 제한 등)은 반영하지 않은 단순 가격이다.
- **미국 지수** `spx`(S&P500)·`comp`(나스닥종합)·`dji`(다우)·`sox`(필라델피아반도체):
  같은 구조에 이동평균 `ma20`·`ma50`·`ma60`·`ma120`·`ma200`. `tr_pbmn*` 없음(KIS 해외지수
  거래량 0). `date` = 그 지수 종가가 있는 최신 미국 거래일 (지수마다 다를 수 있음, 다우 지연 등).
  `spx`만 `cb_next_session` = S&P500 시장 전체 서킷브레이커 `l1_minus7`·`l2_minus13`·
  `l3_minus20` (최근 종가 × 0.93/0.87/0.80). 일봉은 2024-12부터 (FRED SP500·NASDAQCOM·DJIA
  종가와 대조해 백필, SOX는 FRED 없음).
- 날짜 키: 한국 = 한국 영업일, 미국 = 미국 거래일(실행일 아님), FRED = 관측일.
- 숫자는 반올림·단위 환산 없이 원본 그대로.

### history.json

```jsonc
{
  "schema_version": 1,
  "updated_at": "2026-12-09T16:50:10+09:00",   // KST, 마지막 갱신
  "days": { "<한국 거래일 YYYY-MM-DD>": { ...아래 필드... } }   // 최신 날짜가 먼저
}
```

- 갱신: 평일 16:50 실행(`market_snapshot_1650`)이 거래일로 끝난 뒤 1회. 같은 거래일 키는
  덮어쓴다(확정치 반영). 지난 날짜는 매 실행 전 레코드의 국내 필드·지수 지표를 DB와
  대조해 달라진 레코드만 DB 수정치로 다시 쓴다(`kr_refreshed_at`).
- 지수 지표 필드(`kospi_ma20` 등)는 2026-12-12에 추가됐다. 그 전 레코드는 추가 후 첫 16:50
  실행이 그 거래일까지의 일봉으로 한 번 채웠다 (`kr_refreshed_at`은 바꾸지 않음).
- 레코드를 만들지 않는 경우: 휴장일, KOSPI 수집 실패(휴장 판정 불가), 15:45·미국장·수동 실행.
- 보존: 최근 120거래일. 파일이 1MB(1,000,000바이트)를 넘으면
  오래된 날짜부터 더 지운다 (수집기 로그에 WARNING).
- 값이 없으면 null (추정 없음). 단위는 latest.json과 같다 (수급 백만원, 환산 없음).
- 소급분(파일 최초 생성 시 직전 latest.json에 있던 거래일)은 `backfilled: true`.
  FRED 계열은 null(그 시점 공표값을 알 수 없음), `run_*`도 null일 수 있다.
  시계열 비교에서 FRED·lag은 `backfilled: false` 레코드만 쓴다.

| 필드 | 단위 | 설명 |
|---|---|---|
| `kospi_close` | pt | KOSPI 종가 |
| `kospi_chg_pct` | % | KOSPI 전일 대비 등락률 |
| `kospi_high` | pt | KOSPI 고가 |
| `kospi_low` | pt | KOSPI 저가 |
| `kospi_tr_pbmn` | 백만원 | KOSPI 거래대금 |
| `kosdaq_close` | pt | KOSDAQ 종가 |
| `kosdaq_chg_pct` | % | KOSDAQ 전일 대비 등락률 |
| `kosdaq_tr_pbmn` | 백만원 | KOSDAQ 거래대금 |
| `k200f_close` | pt | KOSPI200 선물 근월물 종가 (당일만, tr_code에 근월물 코드) |
| `vkospi` | pt | 변동성지수 종가 |
| `adv_count` | 종목 | KOSPI 상승 종목 수 (당일만, 재수집 없음) |
| `dec_count` | 종목 | KOSPI 하락 종목 수 (당일만) |
| `usdkrw_1530` | 원 | 원/달러 15:30 종가 |
| `ktb3y` | % | 국고채 3년 금리 (금투협 최종호가 15:30, ECOS 817Y002). 당일 ECOS 미공표면 KIS 값(장중일 수 있음, tr_code FHKST03030100/Y0101, is_final=false) → 다음 날 ECOS 공식값으로 수정 |
| `ktb10y` | % | 국고채 10년 금리 (ktb3y와 같은 규칙, KIS 대체 tr_code …/Y0106) |
| `investor_frgn_kospi` | 백만원 | KOSPI 외국인 순매수 금액 |
| `investor_orgn_kospi` | 백만원 | KOSPI 기관 순매수 금액 |
| `investor_prsn_kospi` | 백만원 | KOSPI 개인 순매수 금액 |
| `investor_frgn_kosdaq` | 백만원 | KOSDAQ 외국인 순매수 금액 |
| `frgn_futures_net_all_amt` | 백만원 | 외국인 KOSPI200 선물 순매수 금액 (전 월물, **검증 미완료**) |
| `kospi_ma20` | pt | KOSPI 종가 20일 단순이동평균 |
| `kospi_ma60` | pt | KOSPI 종가 60일 단순이동평균 |
| `kospi_ma120` | pt | KOSPI 종가 120일 단순이동평균 |
| `kospi_rsi14` | 0~100 | KOSPI RSI(14, 와일더 평활) |
| `kospi_tr_pbmn_ratio20` | 배 | KOSPI 당일 거래대금 ÷ 직전 20거래일 평균 (당일 잠정치라 약 5% 낮게 나옴, 다음 날 갱신) |
| `kosdaq_ma20` | pt | KOSDAQ 종가 20일 단순이동평균 |
| `kosdaq_ma60` | pt | KOSDAQ 종가 60일 단순이동평균 |
| `kosdaq_ma120` | pt | KOSDAQ 종가 120일 단순이동평균 |
| `kosdaq_rsi14` | 0~100 | KOSDAQ RSI(14, 와일더 평활) |
| `kosdaq_tr_pbmn_ratio20` | 배 | KOSDAQ 당일 거래대금 ÷ 직전 20거래일 평균 (당일 잠정치라 약 5% 낮게 나옴, 다음 날 갱신) |
| `k200_ma20` | pt | KOSPI200 지수(현물) 종가 20일 단순이동평균 |
| `k200_ma60` | pt | KOSPI200 지수(현물) 종가 60일 단순이동평균 |
| `k200_ma120` | pt | KOSPI200 지수(현물) 종가 120일 단순이동평균 |
| `k200_rsi14` | 0~100 | KOSPI200 지수(현물) RSI(14, 와일더 평활) |
| `k200_tr_pbmn_ratio20` | 배 | KOSPI200 지수(현물) 당일 거래대금 ÷ 직전 20거래일 평균 (당일 잠정치라 약 5% 낮게 나옴, 다음 날 갱신) |
| `k200f_night_session_date` | 날짜 | 이 거래일 06:00에 끝난 야간선물 세션의 시작일 = 직전 한국 거래일 |
| `k200f_night_close` | pt | 그 세션 근월물 종가 (없으면 null, 더 오래된 세션으로 대체하지 않음) |
| `k200f_night_ref_close` | pt | 같은 계약의 세션 시작일 주간 종가 (야간 기준가) |
| `k200f_night_collected_at` | ISO8601 KST | `k200f_night_close` 수집 시각 |
| `us_ref_date` | 날짜 | 직전 미 정규장 = 알려진 미국 거래일 중 이 한국 거래일보다 앞선 최근일 |
| `us_spx_chg_pct` | % | S&P500 등락률 (us_ref_date 세션) |
| `us_comp_chg_pct` | % | 나스닥종합 등락률 (us_ref_date 세션) |
| `us_dji_chg_pct` | % | 다우 등락률 (us_ref_date 세션) |
| `us_sox_chg_pct` | % | 필라델피아반도체 등락률 (us_ref_date 세션) |
| `us_xlk_chg_pct` | % | XLK(기술) 등락률 (us_ref_date 세션) |
| `us_xlc_chg_pct` | % | XLC(커뮤니케이션) 등락률 (us_ref_date 세션) |
| `us_rsp_chg_pct` | % | RSP(S&P500 동일가중) 등락률 (us_ref_date 세션) |
| `us_spy_chg_pct` | % | SPY 등락률 (us_ref_date 세션) |
| `us_hyg_chg_pct` | % | HYG(하이일드 회사채 ETF) 등락률 (us_ref_date 세션) |
| `us_lqd_chg_pct` | % | LQD(투자등급 회사채 ETF) 등락률 (us_ref_date 세션) |
| `us_vix_close` | pt | VIX(Cboe 변동성지수, 16:15 ET 최종값) 종가 (us_ref_date 세션) |
| `us_vix_chg_pct` | % | VIX(Cboe 변동성지수, 16:15 ET 최종값) 등락률 (us_ref_date 세션) |
| `us_spx_ma50` | pt | S&P500 종가 50일 단순이동평균 (us_ref_date 세션 기준, 그날 종가 없으면 null) |
| `us_spx_ma200` | pt | S&P500 종가 200일 단순이동평균 (us_ref_date 세션 기준, 그날 종가 없으면 null) |
| `us_spx_rsi14` | 0~100 | S&P500 RSI(14, 와일더 평활) (us_ref_date 세션 기준, 그날 종가 없으면 null) |
| `us_comp_ma50` | pt | 나스닥종합 종가 50일 단순이동평균 (us_ref_date 세션 기준, 그날 종가 없으면 null) |
| `us_comp_ma200` | pt | 나스닥종합 종가 200일 단순이동평균 (us_ref_date 세션 기준, 그날 종가 없으면 null) |
| `us_comp_rsi14` | 0~100 | 나스닥종합 RSI(14, 와일더 평활) (us_ref_date 세션 기준, 그날 종가 없으면 null) |
| `hy_oas_value` | % | ICE BofA US High Yield OAS — 그날 16:50 실행 시점 DB의 관측일 ≤ us_ref_date 중 최신 값 (소급분은 null) |
| `hy_oas_obs_date` | 날짜 | `hy_oas_value`의 FRED 관측일 |
| `ig_oas_value` | % | ICE BofA US Corporate (IG) OAS — 그날 16:50 실행 시점 DB의 관측일 ≤ us_ref_date 중 최신 값 (소급분은 null) |
| `ig_oas_obs_date` | 날짜 | `ig_oas_value`의 FRED 관측일 |
| `dgs10_value` | % | 미국채 10년 금리 — 그날 16:50 실행 시점 DB의 관측일 ≤ us_ref_date 중 최신 값 (소급분은 null) |
| `dgs10_obs_date` | 날짜 | `dgs10_value`의 FRED 관측일 |
| `dfii10_value` | % | 10년 TIPS 실질금리 — 그날 16:50 실행 시점 DB의 관측일 ≤ us_ref_date 중 최신 값 (소급분은 null) |
| `dfii10_obs_date` | 날짜 | `dfii10_value`의 FRED 관측일 |
| `usd_broad_value` | Index Jan 2006=100 | Nominal Broad U.S. Dollar Index (**DXY 아님**) — 그날 16:50 실행 시점 DB의 관측일 ≤ us_ref_date 중 최신 값 (소급분은 null) |
| `usd_broad_obs_date` | 날짜 | `usd_broad_value`의 FRED 관측일 |
| `credit_data_lag_sessions` | 거래일 (정수) | `hy_oas_obs_date`부터 `us_ref_date`까지의 미국 거래일 수 (같으면 0). `runs.us_last.us_calendar`로 셀 수 없으면 null. FRED는 관측일 D를 D+1 미국 영업일 오전에 공표하므로 16:50 기준 평소 값은 1 |
| `credit_proxy_hyg_minus_ief_pp` | %p | `us_hyg_chg_pct` − `us_ief_chg_pct` (us_ref_date 세션). **ETF 가격 기반 프록시이며 스프레드가 아니다**. 음수 = 하이일드가 국채보다 약함(신용 악화 방향). 하나라도 null이면 null. 소수 6자리 반올림 |
| `backfilled` | bool | true = 그날 16:50 실행이 아니라 나중에 소급 입력한 레코드. 이 경우 FRED 계열(`hy_oas_*`·`ig_oas_*`·`dgs10_*`·`dfii10_*`·`usd_broad_*`·`credit_data_lag_sessions`)은 그 시점 공표값을 알 수 없어 모두 null. 국내·미국 KIS 필드는 확정 종가라 유지. false = 그날 16:50 실행이 쓴 point-in-time 기록 |
| `kr_refreshed_at` | ISO8601 KST | 국내 필드(국내·수급)를 이후 16:50 실행이 DB 수정치(다음 날 재수집 확정값, 출처 정정 등)로 다시 쓴 마지막 시각. 그 외 필드는 처음 쓴 그대로. 갱신 없으면 null |
| `run_generated_at` | ISO8601 KST | 이 레코드를 쓴 16:50 실행 시각. 소급분은 null(실행 기록 없음) |
| `run_failed_metrics` | list | 그 실행에서 수집 실패한 metric 전체 (history 밖 metric 포함). 소급분은 null |
| `run_null_metrics` | list | 이 레코드에서 값이 null인 데이터 필드 (`credit_*`·`run_*`·야간 세션일·수집 시각, 지수 지표(`*_ma*`·`*_rsi14`·`*_tr_pbmn_ratio20`), 소급분의 정책상 null인 FRED 계열 제외) |

## 갱신 시각 (KST)

| 잡 | 시각 | 내용 |
|---|---|---|
| `us_snapshot_0630` | 화~토 06:30 | 미국장 마감 (KIS) + FRED |
| `us_snapshot_0830` | 화~토 08:30 | 재실행 (FRED 늦은 갱신 대비) |
| `market_snapshot_1545` | 평일 15:45 | 한국장 당일 잠정치 |
| `market_snapshot_1650` | 평일 16:50 | 한국장 갱신 + 직전 2거래일 확정치 재수집 + history.json |

한국장 수집 시각 설정: 15:45 / 16:50.
데이터가 그대로여도 실행마다 commit한다 (`generated_at`·`runs` 갱신 = 수집기 실행 기록).
`archive/`·README는 내용이 바뀔 때만 다시 쓴다. 커밋 메시지: `data: kr 2026-12-08 16:50`
(시장, 거래일, 실행 시각 KST).

## metric

### 한국 (`kr`)

| metric | 단위 | 출처 | 설명 |
|---|---|---|---|
| `kospi_close` | pt | KIS FHPUP02120000/0001 | KOSPI 종가 |
| `kospi_chg_pct` | % | KIS FHPUP02120000/0001 | KOSPI 전일 대비 등락률 |
| `kospi_high` | pt | KIS FHPUP02120000/0001 | KOSPI 고가 |
| `kospi_low` | pt | KIS FHPUP02120000/0001 | KOSPI 저가 |
| `kospi_tr_pbmn` | 백만원 | KIS FHPUP02120000/0001 | KOSPI 거래대금 |
| `kospi_open` | pt | KIS FHPUP02120000/0001 | KOSPI 시가 |
| `kosdaq_close` | pt | KIS FHPUP02120000/1001 | KOSDAQ 종가 |
| `kosdaq_chg_pct` | % | KIS FHPUP02120000/1001 | KOSDAQ 전일 대비 등락률 |
| `kosdaq_high` | pt | KIS FHPUP02120000/1001 | KOSDAQ 고가 |
| `kosdaq_low` | pt | KIS FHPUP02120000/1001 | KOSDAQ 저가 |
| `kosdaq_tr_pbmn` | 백만원 | KIS FHPUP02120000/1001 | KOSDAQ 거래대금 |
| `kosdaq_open` | pt | KIS FHPUP02120000/1001 | KOSDAQ 시가 |
| `k200_close` | pt | KIS FHPUP02120000/2001 | KOSPI200 지수(현물) 종가 |
| `k200_chg_pct` | % | KIS FHPUP02120000/2001 | KOSPI200 지수 등락률 |
| `k200_high` | pt | KIS FHPUP02120000/2001 | KOSPI200 지수 고가 |
| `k200_low` | pt | KIS FHPUP02120000/2001 | KOSPI200 지수 저가 |
| `k200_tr_pbmn` | 백만원 | KIS FHPUP02120000/2001 | KOSPI200 구성종목 거래대금 |
| `k200_open` | pt | KIS FHPUP02120000/2001 | KOSPI200 지수 시가 |
| `vkospi` | pt | KIS FHPUP02120000/0503 | 변동성지수 종가 |
| `adv_count` | 종목 | KIS FHPUP02100000/0001 | KOSPI 상승 종목 수 (당일만, 재수집 없음) |
| `dec_count` | 종목 | KIS FHPUP02100000/0001 | KOSPI 하락 종목 수 (당일만) |
| `unch_count` | 종목 | KIS FHPUP02100000/0001 | KOSPI 보합 종목 수 (당일만) |
| `upper_limit` | 종목 | KIS FHPUP02100000/0001 | KOSPI 상한가 종목 수 (당일만) |
| `lower_limit` | 종목 | KIS FHPUP02100000/0001 | KOSPI 하한가 종목 수 (당일만) |
| `investor_frgn_kospi` | 백만원 | KIS FHPTJ04040000/KSP | KOSPI 외국인 순매수 금액 |
| `investor_orgn_kospi` | 백만원 | KIS FHPTJ04040000/KSP | KOSPI 기관 순매수 금액 |
| `investor_prsn_kospi` | 백만원 | KIS FHPTJ04040000/KSP | KOSPI 개인 순매수 금액 |
| `investor_frgn_kosdaq` | 백만원 | KIS FHPTJ04040000/KSQ | KOSDAQ 외국인 순매수 금액 |
| `investor_orgn_kosdaq` | 백만원 | KIS FHPTJ04040000/KSQ | KOSDAQ 기관 순매수 금액 |
| `investor_prsn_kosdaq` | 백만원 | KIS FHPTJ04040000/KSQ | KOSDAQ 개인 순매수 금액 |
| `frgn_futures_net_all_qty` | 계약 | KIS FHPTJ04040000/K2I | 외국인 KOSPI200 선물 순매수 (전 월물, **검증 미완료**) |
| `frgn_futures_net_all_amt` | 백만원 | KIS FHPTJ04040000/K2I | 외국인 KOSPI200 선물 순매수 금액 (전 월물, **검증 미완료**) |
| `k200f_close` | pt | KIS FHKIF03020100 | KOSPI200 선물 근월물 종가 (당일만, tr_code에 근월물 코드) |
| `ktb3y` | % | ECOS 817Y002/010200000 | 국고채 3년 금리 (금투협 최종호가 15:30, ECOS 817Y002). 당일 ECOS 미공표면 KIS 값(장중일 수 있음, tr_code FHKST03030100/Y0101, is_final=false) → 다음 날 ECOS 공식값으로 수정 |
| `ktb10y` | % | ECOS 817Y002/010210000 | 국고채 10년 금리 (ktb3y와 같은 규칙, KIS 대체 tr_code …/Y0106) |
| `usdkrw_final_0200` | 원 | KIS FHKST03030100/FX@KRW | 원/달러 야간장 포함 최종 종가 (익일 02:00, 당일 행 없음) |
| `usdkrw_1530` | 원 | ECOS 731Y003/0000003 | 원/달러 15:30 종가 |
| `k200f_night_close` | pt | KIS FHKIF03020100/CM | KOSPI200 야간선물 근월물 종가 (세션 18:00~익일 06:00, 날짜 = 세션 시작일, 미국장 잡 06:30·08:30이 수집) |
| `k200f_night_high` | pt | KIS FHKIF03020100/CM | 같은 세션 고가 |
| `k200f_night_low` | pt | KIS FHKIF03020100/CM | 같은 세션 저가 |
| `k200f_night_vol` | 계약 | KIS FHKIF03020100/CM | 같은 세션 거래량. 근월물 거래가 없으면 야간 4개 값 null + failed_metrics에 사유 (차월물로 바꾸지 않음) |
| `k200f_night_ref_close` | pt | KIS FHKIF03020100/F | 같은 계약의 세션 시작일 주간 종가 = 야간 기준가 |

### 미국 (`us`)

| metric | 단위 | 출처 | 설명 |
|---|---|---|---|
| `us_comp_close` | pt | KIS FHKST03030100/COMP | 나스닥종합 종가 |
| `us_comp_chg_pct` | % | KIS FHKST03030100/COMP | 나스닥종합 등락률 |
| `us_comp_open` | pt | KIS FHKST03030100/COMP | 나스닥종합 시가 (2024-12부터 백필, FRED 종가 대조) |
| `us_comp_high` | pt | KIS FHKST03030100/COMP | 나스닥종합 고가 (2024-12부터 백필, FRED 종가 대조) |
| `us_comp_low` | pt | KIS FHKST03030100/COMP | 나스닥종합 저가 (2024-12부터 백필, FRED 종가 대조) |
| `us_spx_close` | pt | KIS FHKST03030100/SPX | S&P500 종가 |
| `us_spx_chg_pct` | % | KIS FHKST03030100/SPX | S&P500 등락률 |
| `us_spx_open` | pt | KIS FHKST03030100/SPX | S&P500 시가 (2024-12부터 백필, FRED 종가 대조) |
| `us_spx_high` | pt | KIS FHKST03030100/SPX | S&P500 고가 (2024-12부터 백필, FRED 종가 대조) |
| `us_spx_low` | pt | KIS FHKST03030100/SPX | S&P500 저가 (2024-12부터 백필, FRED 종가 대조) |
| `us_dji_close` | pt | KIS FHKST03030100/.DJI | 다우 종가 |
| `us_dji_chg_pct` | % | KIS FHKST03030100/.DJI | 다우 등락률 |
| `us_dji_open` | pt | KIS FHKST03030100/.DJI | 다우 시가 (2024-12부터 백필, FRED 종가 대조) |
| `us_dji_high` | pt | KIS FHKST03030100/.DJI | 다우 고가 (2024-12부터 백필, FRED 종가 대조) |
| `us_dji_low` | pt | KIS FHKST03030100/.DJI | 다우 저가 (2024-12부터 백필, FRED 종가 대조) |
| `us_sox_close` | pt | KIS FHKST03030100/SOX | 필라델피아반도체 종가 |
| `us_sox_chg_pct` | % | KIS FHKST03030100/SOX | 필라델피아반도체 등락률 |
| `us_sox_open` | pt | KIS FHKST03030100/SOX | 필라델피아반도체 시가 (2024-12부터 백필, FRED 종가 대조) |
| `us_sox_high` | pt | KIS FHKST03030100/SOX | 필라델피아반도체 고가 (2024-12부터 백필, FRED 종가 대조) |
| `us_sox_low` | pt | KIS FHKST03030100/SOX | 필라델피아반도체 저가 (2024-12부터 백필, FRED 종가 대조) |
| `us_vix_close` | pt | KIS FHKST03030100/VIX | VIX(Cboe 변동성지수, 16:15 ET 최종값) 종가 |
| `us_vix_chg_pct` | % | KIS FHKST03030100/VIX | VIX(Cboe 변동성지수, 16:15 ET 최종값) 등락률 |
| `us_{sym}_close` | USD | KIS HHDFS76240000 | 종목·ETF 종가 (tr_code 끝 = 거래소 NAS/NYS/AMS) |
| `us_{sym}_chg_pct` | % | KIS HHDFS76240000 | 등락률 (배당·분배 반영: 종가 ÷ 배당락·분배락 조정 전일 종가 − 1. 종가 자체는 원가) |

`{sym}`: nvda, avgo, mu, crwv, tsm, orcl, xlk, xle, xlf, xlv, xly, xlp, xli, xlb, xlu, xlre, xlc, ewy, spy, rsp, hyg, lqd, ief.

종목·ETF 값은 조회 시점 현재가(시간외 포함)일 수 있어 정규장 16:00 ET 종가가 아닐 수 있다 →
`is_final: false`(잠정). 지수(`us_spx` 등)는 장 마감 확정치라 true.
휴장은 NYSE 거래소 달력으로만 판정한다 (`runs.us_last.us_calendar` = 달력상 거래일).
달력상 거래일인데 지수가 모두 그날 행을 주지 않으면 null + `failed_metrics` 사유 "전 지수 지연".

### FRED (`fred`)

| metric | 단위 | series | 설명 |
|---|---|---|---|
| `fred_dgs10` | % | DGS10 | 미국채 10년 금리 |
| `fred_dfii10` | % | DFII10 | 10년 TIPS 실질금리 |
| `fred_hy_oas` | % | BAMLH0A0HYM2 | ICE BofA US High Yield OAS |
| `fred_ig_oas` | % | BAMLC0A0CM | ICE BofA US Corporate (IG) OAS |
| `fred_usd_broad` | Index Jan 2006=100 | DTWEXBGS | Nominal Broad U.S. Dollar Index (**DXY 아님**) |

FRED 최신 관측치는 `is_final: false`(잠정), 그 이전은 true. 값 "."(결측)은 null.
