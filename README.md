# kospi-market-data

한국장·미국장 마감 데이터 (kospi-analyzer `market_daily` 테이블의 JSON 사본).
수집 잡이 끝날 때마다 자동으로 commit·push된다. 사람이 직접 고치지 않는다.

## 주의 (먼저 읽기)

- **FRED는 구조적으로 미국 1거래일 지연, 당일 방향은 HYG/LQD/IEF.**
  `fred_*` 최신 관측일은 보통 직전 미국 거래일보다 하루 앞선다.
  `stale`은 lag ≥ 2 거래일일 때만 true (lag 1은 정상).
  당일 신용·금리 방향은 `us_hyg_*`(HY), `us_lqd_*`(IG), `us_ief_*`(7-10년 국채)로 본다.
- **`usdkrw_final_0200` ≠ `usdkrw_1530`.**
  `usdkrw_final_0200`은 야간장 포함 최종 종가(익일 02:00), `usdkrw_1530`은 15:30 종가(ECOS).
  `usdkrw_final_0200`은 당일 행이 없다 (야간장 진행 중). 직전 거래일부터 확정치만 있다.
- **`fred_usd_broad` ≠ DXY.**
  FRED DTWEXBGS(Nominal Broad U.S. Dollar Index, 2006-01=100)다. ICE 달러인덱스(DXY)가 아니다.
  DXY는 수집하지 않는다 (KIS 해외지수 마스터에 코드 없음).
- **`frgn_futures_net_all_*`: 검증 미완료.**
  외국인 KOSPI200 선물 순매수, 전 월물 합산. 미니선물 포함 여부 미확인.

## 파일 구조

```
latest.json                 최근 10거래일 (브리핑이 매일 읽는 고정 파일)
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
- 날짜 키: 한국 = 한국 영업일, 미국 = 미국 거래일(실행일 아님), FRED = 관측일.
- 숫자는 반올림·단위 환산 없이 원본 그대로.

## 갱신 시각 (KST)

| 잡 | 시각 | 내용 |
|---|---|---|
| `us_snapshot_0630` | 화~토 06:30 | 미국장 마감 (KIS) + FRED |
| `us_snapshot_0830` | 화~토 08:30 | 재실행 (FRED 늦은 갱신 대비) |
| `market_snapshot_1545` | 평일 15:45 | 한국장 당일 잠정치 |
| `market_snapshot_1650` | 평일 16:50 | 한국장 갱신 + 직전 2거래일 확정치 재수집 |

데이터가 그대로여도 실행마다 commit한다 (`generated_at`·`runs` 갱신 = 수집기 실행 기록).
`archive/` 파일은 값이 바뀔 때만 다시 쓴다. 커밋 메시지: `data: kr 2026-12-08 16:50`
(시장, 거래일, 실행 시각 KST).

## metric

### 한국 (`kr`)

| metric | 단위 | 출처 | 설명 |
|---|---|---|---|
| kospi_close / kosdaq_close | pt | KIS FHPUP02120000 | 지수 종가 |
| kospi_chg_pct / kosdaq_chg_pct | % | KIS FHPUP02120000 | 전일 대비 등락률 |
| kospi_high, kospi_low / kosdaq_high, kosdaq_low | pt | KIS FHPUP02120000 | 고가·저가 |
| kospi_tr_pbmn / kosdaq_tr_pbmn | 백만원 | KIS FHPUP02120000 | 거래대금 |
| vkospi | pt | KIS FHPUP02120000/0503 | 변동성지수 종가 |
| adv_count, dec_count, unch_count | 종목 | KIS FHPUP02100000 | KOSPI 상승·하락·보합 종목 수 (당일만, 재수집 없음) |
| upper_limit, lower_limit | 종목 | KIS FHPUP02100000 | KOSPI 상한가·하한가 종목 수 (당일만) |
| investor_{frgn,orgn,prsn}_kospi | 백만원 | KIS FHPTJ04040000/KSP | KOSPI 외국인·기관·개인 순매수 금액 |
| investor_{frgn,orgn,prsn}_kosdaq | 백만원 | KIS FHPTJ04040000/KSQ | KOSDAQ 외국인·기관·개인 순매수 금액 |
| frgn_futures_net_all_qty | 계약 | KIS FHPTJ04040000/K2I | 외국인 KOSPI200 선물 순매수 (전 월물, **검증 미완료**) |
| frgn_futures_net_all_amt | 백만원 | KIS FHPTJ04040000/K2I | 같은 항목 금액 (**검증 미완료**) |
| k200f_close | pt | KIS FHKIF03020100 | KOSPI200 선물 근월물 종가 (tr_code에 근월물 코드) |
| ktb3y / ktb10y | % | KIS FHKST03030100 | 국고채 3년·10년 금리 |
| usdkrw_final_0200 | 원 | KIS FHKST03030100/FX@KRW | 원/달러 야간장 포함 최종 종가 (당일 행 없음) |
| usdkrw_1530 | 원 | ECOS 731Y003/0000003 | 원/달러 15:30 종가 |

### 미국 (`us`)

| metric | 단위 | 출처 | 설명 |
|---|---|---|---|
| us_{comp,spx,dji,sox}_close | pt | KIS FHKST03030100 | 나스닥종합·S&P500·다우·필라델피아반도체 종가 |
| us_{comp,spx,dji,sox}_chg_pct | % | KIS FHKST03030100 | 등락률 |
| us_{sym}_close | USD | KIS HHDFS76240000 | 종목·ETF 종가 (tr_code 끝 = 거래소 NAS/NYS/AMS) |
| us_{sym}_chg_pct | % | KIS HHDFS76240000 | 등락률 |

`{sym}`: 종목 nvda, avgo, mu, crwv, tsm, orcl / 섹터 ETF xlk, xle, xlf, xlv, xly, xlp,
xli, xlb, xlu, xlre, xlc / ewy, spy, rsp / 신용·금리 대용 hyg, lqd, ief.

### FRED (`fred`)

| metric | 단위 | series | 설명 |
|---|---|---|---|
| fred_dgs10 | % | DGS10 | 미국채 10년 금리 |
| fred_dfii10 | % | DFII10 | 10년 TIPS 실질금리 |
| fred_hy_oas | % | BAMLH0A0HYM2 | ICE BofA US High Yield OAS |
| fred_ig_oas | % | BAMLC0A0CM | ICE BofA US Corporate (IG) OAS |
| fred_usd_broad | Index Jan 2006=100 | DTWEXBGS | Nominal Broad U.S. Dollar Index (**DXY 아님**) |

FRED 최신 관측치는 `is_final: false`(잠정), 그 이전은 true. 값 "."(결측)은 null.
