# Real_estate_data_analysis_project
부동산 데이터를 분석하여 전세 사기 이후 서울시 부동산에 관한 인사이트를 도출하는 탐색적 데이터 분석 프로젝트

## 폴더 구조

데이터는 용량 문제(원본 CSV 약 385MB)로 저장소에 포함하지 않습니다. 이 저장소 폴더와 같은 위치에 `data/` 폴더를 두고 실행합니다.

```
real-estate-project/
├── data/                       ← 저장소에 포함되지 않음
│   ├── raw_data/
│   │   ├── real_estate_sale_rawdata/   (apartment, officetel, villa, single_multi .xlsx)
│   │   └── real_estate_sale_COFIX_data/
│   ├── 서울_자치구_경계_2017.geojson
│   ├── 서울시_1인가구_연령통계.csv
│   ├── 전국_연령별_월소득.csv
│   ├── 전세가율데이터.csv
│   ├── 지역구별_가구원수_통계.csv
│   ├── 지역구별_연령별_인구.csv
│   └── 한국은행 기준금리 및 여수신금리_23231154.csv
└── real-estate-analysis/       ← 이 저장소
```

## 실행 순서

| 순서 | 노트북 | 입력 | 출력 |
|---|---|---|---|
| 1 | `01_real_estate_preprocessing_1.ipynb` | `data/raw_data/real_estate_sale_rawdata/*.xlsx` | `data/서울시_전월세_데이터.csv` |
| 2 | `02_real_estate_preprocessing_2.ipynb` | `data/서울시_전월세_데이터.csv` | `data/서울시_전월세_분석데이터.parquet` |
| 3 | `03_real_estate_analysis.ipynb` | 분석데이터 parquet + 보조 통계 | 분석 결과 |

`02_real_estate_analysis_before_cleanup.ipynb`는 정리 전 분석 노트북입니다.

노트북은 `real-estate-analysis/` 폴더에서 실행해야 `../data` 경로를 찾습니다.
