# BOSSPROFIT

식재료 시장가격 예측을 매장 메뉴 수익성 분석과 연결해, 외식 자영업자가 “어떤 재료를 미리 확인하고 어떤 행동을 해야 하는지” 판단할 수 있게 돕는 의사결정 서비스입니다.

## 프로젝트 출처와 개발 범위

이 저장소는 [BossProfit 팀 프로젝트](https://github.com/Seongmiin2/BossProfit)를 기반으로 개인 기능 확장을 진행하기 위해 분리한 독립 저장소입니다. 팀 프로젝트의 기존 코드와 커밋 이력을 유지하며, 아래 기능 설명에는 팀 전체의 개발 결과가 포함되어 있습니다.

- **팀 프로젝트 기준 버전:** [`0edd2e9`](https://github.com/Seongmiin2/BossProfit/commit/0edd2e96f8c094677a5652c998bfe7f2aa810653)
- **개인 확장 현황:** 저장소 분리와 소개 문서 정리 완료. 추가 기능은 아직 구현하지 않았습니다.
- **실행 범위:** Django·Vite 기반 로컬 실행 프로젝트이며, 배포 서비스나 운영 성과로 소개하지 않습니다.

### 팀 프로젝트에서의 주요 기여

아래는 `theoyun52` 계정의 커밋에서 확인할 수 있는 주요 변경입니다. 전체 프로젝트를 단독 개발했다는 의미는 아닙니다.

| 영역 | 기여 내용 | 변경 기록 |
| --- | --- | --- |
| 인증·관리 화면 | JWT 인증, 메뉴·재료 CRUD 폼, 시계열 차트 관련 구현 | [`823e30a`](https://github.com/theoyun52/BossProfit/commit/823e30a83f) |
| 매출 분석 | 월별 매출 캘린더와 일별 매출 조회 API·화면 구현 | [`4655a45`](https://github.com/theoyun52/BossProfit/commit/4655a455daeab18e587d43080d17d81abc8962c6) |
| 예측 모델 | 글로벌 LightGBM 분위 예측 모델, 학습·백테스트 명령, 기존 예측 엔진 연동 | [`343ef34`](https://github.com/theoyun52/BossProfit/commit/343ef34e5b5715384f44af5ff397ed95d1128b32) |

### 개인 확장 기록

| 구분 | 내용 | 상태 |
| --- | --- | --- |
| 개발 기반 | 기존 커밋 이력을 보존한 독립 저장소 구성 | 완료 |
| 문서 | 팀 프로젝트 출처와 개인 기여 범위 정리 | 완료 |
| 추가 기능 | 첫 확장 기능의 범위와 검증 기준 선정 | 예정 |

> 핵심 원칙: 검증되지 않은 정확도·매출 개선 수치는 화면과 문서에 확정값처럼 노출하지 않습니다.

## 발표 자료

- [BOSSPROFIT.pptx](BOSSPROFIT.pptx)

## 핵심 기능

| 영역 | 구현 내용 | 상태 |
| --- | --- | --- |
| 인증·온보딩 | JWT 로그인/회원가입, 매장 멤버십, 온보딩 상태 관리 | 구현 |
| 매장 데이터 | 재료·메뉴·레시피 CRUD, 본사 납품 재료 구분 | 구현 |
| POS 데이터 | 수원세류점 POS 엑셀 import, 병합셀 처리, 중복 방지 | 구현 |
| 수익성 계산 | 레시피 원가, 홀/포장/배달 채널별 마진, 메뉴 신호등 | 구현 |
| 매출 분석 | 일자별 매출 캘린더, 메뉴별 매출표, 상위 메뉴 추이 | 구현 |
| 시장 예측 | Base → Weather → Residual 단계형 예측 엔진 | 구현 |
| ML 예측 | 장기 horizon용 글로벌 LightGBM 분위 모델, 통계 모델 폴백 | 구현 |
| 추천 | 예측 변동률 기반 BUY/WATCH/AVOID 구매 권고 | 구현 |
| 생성형 AI | 매장 데이터 기반 “사장님 119” Q&A, 리포트 요약 | 구현 |
| RAG/pgvector | 시장 주간 문서 검색 구조 | 설계·일부 |
| 배포 | 로컬 실행(Django + Vite) | 미배포 |

## 서비스 흐름

```text
시장 가격 데이터 수집
  → 품목별 가격 예측
  → 내 매장 재료·레시피와 연결
  → 메뉴 원가/마진 영향 계산
  → 구매 권고와 행동계획 저장
```

## 예측·추천 구조

최종 예측값은 하나의 블랙박스가 아니라 단계별 성분으로 저장합니다.

```text
final_prediction
= base_prediction
+ weather_adjustment
+ residual_adjustment
```

| 단계 | 모델/방식 | 설명 |
| --- | --- | --- |
| Base | `BasePriceModel` | 최근 가격의 감쇠 로그추세 + 요일 계절성 기반 통계 baseline |
| Weather/Supply | `WeatherSupplyImpactModel` | 주산지 기상 노출 feature의 학습 보정값이 있을 때만 반영, 없으면 0 |
| LightGBM | 글로벌 분위 모델 | 장기 horizon에서 `log(p_t+h / p_t)`를 예측하는 LightGBM quantile 모델 |
| Residual | `ResidualCorrectionModel` | rolling-origin OOF 잔차 평균을 표본 수 기반 shrinkage로 보정 |
| Interval | `IntervalCalibration` | OOF 오차 또는 LightGBM quantile/conformal 보정으로 예측구간 산출 |

단기 horizon은 통계 모델 또는 last-value 기준선이 우선이며, LightGBM 아티팩트가 없거나 적용 조건을 만족하지 않으면 자동 폴백합니다.

추천은 예측 변동률을 행동 언어로 변환합니다.

| 예상 변동률 | 추천 |
| --- | --- |
| `≥ +3%` | BUY: 미리 구매 검토 |
| `-3% ~ +3%` | WATCH: 관망 |
| `≤ -3%` | AVOID: 구매 보류 |

## 데이터베이스 구성

Django ORM 기반 관계형 DB를 사용합니다. 개발 환경은 SQLite이며, 서비스 내부에서는 ORM과 계산 서비스로 데이터를 조회·계산합니다.

주요 데이터 그룹:

- 매장 데이터: `Store`, `Ingredient`, `Menu`, `RecipeItem`, `DailyMenuSale`, `ActionPlan`
- 수익성 데이터: `ProfitAssumption`, `MenuProfitSnapshot`, `PurchasePriceObservation`
- 시장 데이터: `MarketItem`, `MarketPriceObservation`, `WholesaleAuctionObservation`
- 기상·수급 데이터: `WeatherObservation`, `WeatherForecastSnapshot`, `WeatherExposureFeature`, `ProductionStatistic`
- 예측·평가 데이터: `ForecastRun`, `ForecastPoint`, `ForecastComponent`, `MarketForecast`, `OutOfFoldForecast`, `ResidualObservation`, `ForecastCalibration`, `MarketModelMetric`
- 수집 lineage: `IngestionRun`, `RawSourcePayload`

전체 모델 정의:

- [bossprofit/profit/models.py](bossprofit/profit/models.py)
- [bossprofit/accounts/models.py](bossprofit/accounts/models.py)

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Frontend | Vue 3, Vite, Pinia, Vue Router, Chart.js, Bootstrap, Axios |
| Backend | Django 5, Django REST Framework, SimpleJWT, django-cors-headers |
| DB | SQLite(개발), Django ORM |
| Data/ML | openpyxl, LightGBM, scikit-learn, 자체 통계 예측 엔진 |
| AI | OpenAI SDK 호환 API, GMS gateway 지원, 규칙 기반 fallback |
| Test | Django test, Playwright |

## 실행 방법

### Backend

```bash
cd bossprofit
python manage.py migrate
python manage.py loaddata bootstrap
python manage.py runserver 127.0.0.1:8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev -- --host 127.0.0.1
```

접속:

- Frontend: <http://127.0.0.1:5173/>
- API: <http://127.0.0.1:8000/api/v1/>

## 주요 명령

```bash
# POS 엑셀 적재
python manage.py import_store_sales_xlsx "<엑셀파일>" \
  --username <사용자명> --store-name "<매장명>" --region "<지역>"

# 시장·기상 데이터 수집
python manage.py ingest_kamis_daily
python manage.py ingest_kamis_period
python manage.py ingest_wholesale_auctions
python manage.py ingest_kma_asos
python manage.py ingest_kma_short_forecast
python manage.py ingest_kma_mid_forecast
python manage.py build_weather_exposures

# 예측·평가·추천
python manage.py train_lightgbm_forecast
python manage.py run_market_forecast
python manage.py backtest_market_forecast
python manage.py backtest_lightgbm
python manage.py rebuild_market_rankings
```

수집 환경변수와 상세 설명은 [bossprofit/DATA_PIPELINE.md](bossprofit/DATA_PIPELINE.md)를 참고하세요.

## 검증

```bash
cd bossprofit
python manage.py test
python manage.py makemigrations --check --dry-run

cd ../frontend
npm run build
npx playwright test
```

## 실행 화면

| 화면 | 데스크톱 | 모바일 |
| --- | --- | --- |
| 랜딩 | ![landing-desktop](artifacts/ui/landing-desktop.png) | ![landing-mobile](artifacts/ui/landing-mobile.png) |
| 대시보드 | ![dashboard-desktop](artifacts/ui/dashboard-desktop.png) | ![dashboard-mobile](artifacts/ui/dashboard-mobile.png) |
| 메뉴·수익성 | ![menus-desktop](artifacts/ui/menus-desktop.png) | ![menus-mobile](artifacts/ui/menus-mobile.png) |
| 분석 리포트 | ![report-desktop](artifacts/ui/report-desktop.png) | ![report-mobile](artifacts/ui/report-mobile.png) |
| 시장 상세 | ![market-desktop](artifacts/ui/market-desktop.png) | ![market-mobile](artifacts/ui/market-mobile.png) |

## 참고 문서

- [초기 기획서 (PJT 07)](docs/history/initial-plan.md) — 원가·재고·수익률 중심의 초기 서비스 구상
- [BOSSPROFIT_DEVELOPMENT_PLAN.md](BOSSPROFIT_DEVELOPMENT_PLAN.md)
- [BOSSPROFIT_MASTER_REPORT.md](BOSSPROFIT_MASTER_REPORT.md)
- [bossprofit/DATA_PIPELINE.md](bossprofit/DATA_PIPELINE.md)
- [bossprofit/SETUP.md](bossprofit/SETUP.md)
- [AGENTS.md](AGENTS.md)
