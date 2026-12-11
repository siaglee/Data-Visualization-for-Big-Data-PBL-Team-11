# Visualizing the Conditional Network of Polydrug Use and Personality : Distinguishing the Number and Composition of Drugs Used

다중 약물 동시 사용 네트워크와 군집별 성격 프로파일
관심 분야의 문제를 데이터로 분석하고, 그 결과를 논문과 학회 발표로 발전시킨 연구입니다. 이 저장소에는 분석에 쓴 데이터, 전체 코드, 그림과 표, 최종 보고서가 들어 있습니다.

연구 배경
약물을 하나만 쓰는 사람은 생각보다 적습니다. 이 자료에서도 응답자의 절반이 최근 1년 안에 14종 중 2종 이상을 썼습니다. 그런데 위험 요인 연구는 약물을 하나씩 따로 보는 경우가 많아서, 어떤 약물이 서로 묶여 쓰이는지와 그 묶음마다 사용자의 성격이 다른지는 덜 다뤄졌습니다. 우리는 약물 사이의 연결 구조를 네트워크로 먼저 그리고, 그 구조 단위로 성격과 충동성을 비교했습니다.

연구 질문은 다음과 같습니다.
1. 다른 약물을 통제해도 남는 직접 연결은 무엇인가
2. 약물은 어떤 군집으로 묶이고, 그 구조는 표본이 바뀌어도 유지되는가
3. 같이 쓰이는 약물에는 어떤 공통점이 있는가
4. 성격은 사용량(몇 종)과 사용 유형(어느 군집) 중 무엇과 더 관련 있는가

데이터
UCI Drug Consumption (Quantified) 설문 자료입니다. 응답자 1,885명 중 가상 약물 Semeron을 썼다고 답한 8명을 빼고 1,877명을 분석했습니다. 약물 14종은 "최근 1년 안에 사용"을 기준으로 0/1로 바꿨고, 성격은 NEO-FFI-R 5요인, 충동성은 BIS-11, 감각추구는 ImpSS 점수를 썼습니다. 출처, 변수, 전처리 기준은 data/README.md에 있습니다.

분석 방법
- 단순 연관 - phi 계수, lift, Fisher 정확검정(BH 보정)
- 직접 연결 - Ising 조건부 네트워크(L1 로지스틱 회귀, EBIC)
- 군집 - Louvain, 모듈성
- 안정성 - 부트스트랩 200회, 최근 10년 기준 민감도
- 공통점 - PCA, 약리 분류 순열검정
- 성격 비교 - 연령·성별·교육 보정 OLS(HC3), 위계 회귀 ΔR²

결과
직접 연결은 52개였고 모듈성 Q는 0.234입니다. 코카인이 연결 12개로 허브 역할을 합니다. 약물은 세 군집으로 묶였습니다.
- 군집 1 각성제·아편계: 코카인, 크랙 코카인, 암페타민, 벤조디아제핀, 메타돈, 헤로인
- 군집 2 클럽 약물: 엑스터시, 케타민, 아밀 나이트라이트
- 군집 3 대마·환각제: 대마, LSD, 환각 버섯, 합법 환각물질, 휘발성 물질
부트스트랩 200회 중 세 군집이 다시 나온 것은 60%였습니다. 군집 1은 다른 군집과 4~7%만 섞였고, 군집 2와 3 사이(43%)가 가장 흐렸습니다. 군집별로 관련 있는 성격은 달랐는데, 보정 회귀 계수로 군집 1은 신경증(+0.18), 군집 2는 외향성(+0.17), 군집 3은 개방성(+0.30)이 눈에 띄었습니다.

한계
- 한 시점의 설문이라 인과를 말할 수 없습니다.
- 영미권 온라인 자발적 표본이라 일반 인구로 확대할 수 없습니다.
- "동시 사용"은 1년 안에 둘 다 썼다는 뜻이고, 같은 자리에서 썼는지는 알 수 없습니다.
- 2군집과 3군집의 모듈성이 비슷해서(0.238, 0.234) 군집 수는 해석 가능성을 보고 연구자가 골랐습니다.
- 약물 사용은 자기 보고입니다.

폴더 구성
README.md
requirements.txt
data/             원자료, 전처리 결과, 데이터 출처 설명
code/             전체 분석 노트북 (drug_network_analysis.ipynb)
visualization/    그림 1~6(600dpi), 결과 표 CSV, 학회 발표자료 PDF
docs/             최종 보고서 (PDF, Word)
​
실행 방법
1. 저장소를 내려받습니다.
2. pip install -r requirements.txt (Python 3.10 이상)
3. code/에서 jupyter lab을 열고 drug_network_analysis.ipynb를 처음부터 끝까지 실행합니다. 4~10분 걸립니다.
그림은 visualization/figures, 표는 visualization/tables에 저장됩니다. 마지막 셀이 보고서의 핵심 수치(연결 52개, Q 0.234 등)와 맞는지 확인해 줍니다. Colab에서도 저장소를 clone한 뒤 같은 노트북으로 실행할 수 있습니다.

용어
보고서와 노트북의 "사용량 층 / 유형 층"은 논문의 "사용 약물 수 / 사용 약물 조합"과 같은 개념입니다. 사용량 층은 총 몇 종을 쓰는가, 유형 층은 어느 군집의 약물을 쓰는가를 가리킵니다.

출처
데이터: UCI Drug Consumption (Quantified), CC BY 4.0, DOI 10.24432/C5TC7S
인용: Fehrman, E., Egan, V., & Mirkes, E. (2015). Drug Consumption (Quantified) [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TC7S
소개 논문: Fehrman et al. (2017), The Five Factor Model of personality and evaluation of drug consumption risk, Data Science (Springer), pp. 231–242
이 저장소의 코드 정리와 문서화에는 Claude(Anthropic)를 사용했습니다.
