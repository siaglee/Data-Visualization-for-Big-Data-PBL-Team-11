# data/ 사용한 데이터와 출처

## 구성
| 경로 | 내용 | 비고 |
| --- | --- | --- |
| `raw/drug_consumption.data` | UCI 원자료 (1,885행 × 32열, 헤더 없음) | **수정하지 않음** |
| `processed/drug_clean.csv` | 전처리 결과 (1,877행) | 노트북 1절이 생성 |
| `processed/W_year.npy` | Ising 네트워크 가중치 행렬 (14×14) | 노트북 5절이 생성 |
| `processed/W_boot.npy` | 부트스트랩 200회 가중치 (200×14×14) | 노트북 6절이 생성 |

## 출처
- 데이터셋: **Drug Consumption (Quantified)**, UCI Machine Learning Repository (2016-10-16 기증, 데이터셋 번호 373)
- 주소: https://archive.ics.uci.edu/dataset/373/drug+consumption+quantified
- 수집: Elaine Fehrman (Leicester 대학), 2011년 3월~2012년 3월 온라인 설문
- 소개 논문: Fehrman, E., Muhammad, A. K., Mirkes, E. M., Egan, V., Gorban, A. N. (2017). *The Five Factor Model of personality and evaluation of drug consumption risk.* In: Data Science (Springer), pp. 231–242. arXiv:1506.06297
- **이용 조건**: Creative Commons Attribution 4.0 International (CC BY 4.0). 출처를 밝히면 공유·변형 가능
- DOI: 10.24432/C5TC7S
- 인용: Fehrman, E., Egan, V., & Mirkes, E. (2015). Drug Consumption (Quantified) [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TC7S

## 변수 (원자료 32열)
- 인구통계 5개: 나이, 성별, 교육, 국가, 인종 (정량화된 값)
- 성격·충동성 7개: NEO-FFI-R 신경증·외향성·개방성·친화성·성실성, BIS-11 충동성, ImpSS 감각추구
- 약물 사용 19개: 알코올 등 18종 + 가상 약물 Semeron(과장 응답 탐지용). 값은 `CL0`(사용 안 함)~`CL6`(지난 하루 사용)

## 전처리 기준 요약 (자세한 내용은 노트북 1절)
1. Semeron 사용 응답자 8명 제외 → **1,877명**
2. 사용 여부 = 최근 1년 이내(`CL3` 이상). 14종만 분석(알코올·니코틴·카페인·초콜릿 제외)
3. 극단값·미사용자는 삭제하지 않음
4. 정량화 값은 라벨로 복원하고 원래 값은 `*_q` 열에 보존

## 주의
- 영국·미국 응답이 85%, 18~34세 60%, 백인 91%인 **자발적 온라인 표본**이다. 일반 인구 추정에 쓸 수 없다.
- `Meth` 열은 *methamphetamine*이 아니라 **methadone(메타돈)** 이다.
