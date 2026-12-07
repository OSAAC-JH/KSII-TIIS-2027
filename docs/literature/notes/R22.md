# R22 Translation of User Crochet Patterns to CrochetPARADE Syntax Using Large Language Models

## 식별 및 접근
- 저자 / 연도 / 출판처: Rachael Dias, Kayvan Karim (Heriot-Watt University Dubai) / 2025 / AAAI Summer Symposium Series (SuSS-25), Proceedings of the AAAI Symposium Series vol. 6 no. 1, pp. 200–208.
- DOI / URL: https://doi.org/10.1609/aaaiss.v6i1.36054. PDF에는 DOI가 인쇄되어 있지 않다. 저장된 Crossref의 R22 기록(`data/crossref_check.json`)과 PDF의 제목, 저자 2명, 권(6), 쪽 범위(200–208)이 모두 일치해 R22로 식별했다(2026-12-07). 출판사 랜딩 페이지와의 판본 대조는 남아 있다. 데이터셋: https://github.com/rachaelteresa/StitchSwitch (p. 207).
- 원문 파일: [로컬 PDF](../../../references/Translation%20of%20User%20Crochet%20Patterns%20to%20CrochetPARADE%20Syntax%20Using%20Large%20Language%20Models.pdf) (OneDrive `references/` 원본)
- 버전: AAAI 심포지엄 판형, 9 PDF쪽, 인쇄 200–208쪽. PDF 생성일 2025-08-01. 출판본으로 보이나 DOI는 PDF에서 확인하지 못했다.
- 확인 범위: 원문 전체(서론, 배경, 방법, 평가, 결론·한계). 참고문헌은 훑어봄.
- 읽기 방법과 제약: `pdftotext -layout` 추출 후 PDF 1·4·5·6·7·8쪽 렌더(80 dpi)로 지면 확인. 인쇄 쪽 = PDF 쪽 + 199. 표 2·3은 추출 텍스트에서 열 배치가 섞여 렌더 지면으로 값을 대조했다.
- 확인일: 2026-12-07

## 핵심 요약
- 연구 목적과 질문: 사용자가 일반 표기로 쓴 크로셰 패턴을 CrochetPARADE(크로셰 패턴 렌더러·분석기·디버거) 문법으로 번역하는 데 LLM을 쓸 수 있는지 평가한다. 동기는 초보자가 패턴을 만들고 수정할 때 필요한 공간 추론 부담을 줄이는 것이다 (p. 200 Introduction).
- 문헌 유형, 방법 및 맥락: 기술 평가 연구. 저자가 직접 작성한 패턴과 저작권이 만료된 공개 패턴에서 109개 패턴을 모아 수작업으로 CrochetPARADE로 번역·검증했다 (pp. 203–204). 오픈 모델 5개(Llama3.2-3b, Llama3.1-8b, DeepSeek-R1-Distill-Llama-8b, Qwen2-7b, Mistral-7b)를 기준 추론, few-shot(예시 3개), LoRA 미세조정(8-fold)으로 비교했다 (p. 204). 사람 참가자 연구는 없다.
- 주요 결과: 기준 추론은 모든 출력이 문법 오류였다 (pp. 204–205). few-shot 최고는 Qwen2-7b(정확도 24.3%, 문법 정확성 40.8%) (p. 205 표 2·3). 미세조정 최고 정확도는 DeepSeek-R1-Distill-Llama-8b 74%, 문법 정확성 최고는 Qwen2-7b 87.5% (p. 206 표 4·5). chrF 최고는 DeepSeek 0.851 (p. 206, p. 207 그림 9).
- 한계와 적용 범위: 저자 명시 — 패턴 복잡도에 따라 정확도가 달라지고 라벨(Class L) 처리에 취약, 데이터셋이 크로셰 기능 전체를 포괄하지 못함, 수작업 검증이 확장성을 제한 (p. 207 Limitations). 분석자 관찰 — 정확도는 저자가 3D 렌더의 스티치 수·종류를 수작업 비교하여 판정했으며 평가자 수·평가자 간 신뢰도는 보고되지 않았다. 결론의 "74% syntactic accuracy" 표현은 표 4(전체 정확도 74%)·표 5(DeepSeek 문법 정확성 82.5%)와 용어가 어긋난다.

## 연구 질문과의 관련성
- RQ1 관찰·표현: 입력은 제작자가 쓴 자연어 패턴 텍스트(제작자 입력)다. 카메라·센서 관찰은 없다. 출력 DSL과 그 3D 렌더는 도출 표현이다.
- RQ2 피드백·판단: 시스템이 제작자에게 조언하는 평가는 없다. 생성 결과의 검증은 CrochetPARADE 실행(문법), 3D 렌더 대비 수작업 비교(정확도), 일부 예시의 실제 뜨개 사진(그림 7·8)으로 이루어진다. 사용자 대상 검증 시스템은 향후 과제로만 제시된다 (p. 207).
- RQ3 수행·학습: 제작자 없는 기술 성능(6.1)의 직접 근거. 사용자 경험, 학습, 유지·전이는 해당 없음.
- 직접 근거: 크로셰 패턴 형식 변환의 정확도·문법 정확성. 간접 관련: 작은 문법 차이가 실물 형상을 크게 바꾼다는 예시(5.4 검증 논의).

## 인용 근거
| ID | 활용할 주장 또는 사실 (패러프레이즈) | 근거 위치 | 확인 상태와 범위 | 주의·맥락 |
|---|---|---|---|---|
| E01 | 데이터셋은 저자 작성 패턴과 저작권 만료 공개 패턴(두 웹사이트)에서 수집한 109개 패턴이다. 각 패턴을 매뉴얼에 따라 줄 단위로 수작업 번역하고 CrochetPARADE로 실행해 문법을 확인한 뒤, 사진이 있으면 3D 렌더와 비교했다. | p. 203 (PDF 4쪽) Data Collection, Data Translation and Compilation; p. 204 (PDF 5쪽) | 원문 지면 확인 | 8개 학습/테스트 분할(클래스별 약 1/8 테스트), 검증 세트 없음 (p. 204). |
| E02 | 평가 모델은 오픈 모델 5개(Llama3.2-3b, Llama3.1-8b, DeepSeek-R1-Distill-Llama-8b, Qwen2-7b, Mistral-7b)이며, Unsloth로 기준 추론·few-shot(예시 3개)·LoRA 미세조정을 수행했다. | p. 204 (PDF 5쪽) Initial Testing and LLM Selection, LLM Pattern Generation Approaches | 원문 지면 확인 | 실행 하드웨어, 로컬/원격 여부, 학습 하이퍼파라미터 값, 실험 시점은 보고 없음. |
| E03 | 기준 추론에서는 어떤 모델도 CrochetPARADE 문법을 알지 못해 모든 출력이 문법 오류였고, 플랫폼 이름의 확장형을 지어내는 등 언어 규칙을 추측했다. | pp. 204–205 (PDF 5–6쪽) Baseline Testing | 원문 지면 확인 | 수치 표 없이 서술로 보고. |
| E04 | few-shot에서 정확도 최고는 Qwen2-7b 24.3%, 문법 정확성 최고도 Qwen2-7b 40.8%였다. 다섯 모델 모두 라벨(L)과 라벨+부착점(LA) 클래스에서 정확도 0%였다. | p. 205 (PDF 6쪽) 표 2·3, 그림 5 | 원문 지면 확인 | DeepSeek few-shot 정확도 15.5%. |
| E05 | 8-fold 교차검증 미세조정에서 전체 정확도는 DeepSeek-R1-Distill-Llama-8b 74%, Qwen2-7b 70.2%, Mistral-7b와 Llama3.1-8b 69.2%, Llama3.2-3b 46%였다. 문법 정확성은 Qwen2-7b가 87.5%로 가장 높았고 DeepSeek은 82.5%였다. | p. 206 (PDF 7쪽) 표 4·5, 그림 6; p. 205 본문 | 원문 지면 확인 | 클래스별 표본 수가 작아 클래스별 백분율은 불안정할 수 있음(분석자 관찰; 클래스별 n은 보고 없음). |
| E06 | 정확도는 정확한 문자열 일치가 아니라, 1,500개 이상의 패턴을 수작업 비교하여 3D 렌더의 스티치 수와 스티치 종류를 확인하는 방식으로 판정했다. 문법 정확성은 CrochetPARADE에서 오류 없이 실행되는 패턴 수로 정의했다. | p. 204 (PDF 5쪽) Evaluation Strategy and Results | 원문 지면 확인 | 평가자 수·독립성·평가자 간 신뢰도 보고 없음. 결론에서는 "expert review"를 결합한 평가 틀이라고 표현 (p. 207). |
| E07 | 미세조정 출력의 평균 chrF는 DeepSeek 0.851, Qwen2-7B 0.839, Mistral-7B 0.837, Llama-8B 0.819, Llama-3B 0.737이었다. | p. 206 (PDF 7쪽) chrF Evaluation; p. 207 (PDF 8쪽) 그림 9 | 원문 지면 확인 | 문자 수준 유사도이며 실행 정답성과 다름. |
| E08 | 원뿔 패턴 예시에서 Llama3.2-3b 출력이 높은 코인 treble crochet(tr) 대신 낮은 코인 single crochet(sc)를 써 결과가 원뿔보다 원형에 가까워졌다. 그림 7·8은 CrochetPARADE 렌더와 실제로 뜬 결과물 사진을 나란히 보인다. | p. 206 (PDF 7쪽) 그림 7·8 및 본문 | 원문 지면 확인 | 실물 제작은 예시 그림으로만 제시되며 누가 몇 개를 떴는지, 체계적 실물 검증인지 보고 없음. |
| E09 | 결론은 최고 모델이 "74% syntactic accuracy"를 달성했고 미세조정이 few-shot보다 58.5% 개선했다고 쓴다. | p. 207 (PDF 8쪽) Conclusion | 원문 지면 확인 | 표 4의 74%는 전체 정확도이고 DeepSeek의 문법 정확성은 82.5%(표 5). 58.5는 DeepSeek의 74%−15.5%(few-shot 정확도)와 일치하는 퍼센트포인트 차이로 보인다(분석자 계산). 인용 시 표 값을 사용한다. |
| E10 | 저자는 라벨 클래스 취약, 데이터셋 범위 한계, 수작업 검증의 확장성 한계를 밝히고, 강화학습·실시간 사용자 피드백과 사용자용 출력 검증 시스템을 향후 과제로 제시한다. | p. 207 (PDF 8쪽) Limitations and Future Work | 원문 지면 확인 | 사용자 연구는 수행되지 않음. |

## 직접 인용 후보
- 없음.

## 본문 활용 및 연결
- 잠정 제안: 4.2 Expert records and maker input(제작자가 쓴 크로셰 패턴 텍스트 입력)과 6.1 Technical outcomes에서 [인접] 역할. 제작자가 실제로 사용한 평가가 없으므로 [핵심] 물리 공예 적용 사례로 보지 않는다. 5.4에서는 작은 문법 차이가 실물 형상을 바꾼다는 그림 7·8 예시를 생성 절차 검증의 맥락으로 신중히 언급할 수 있다(실물 검증의 체계성 미보고).
- 연결 논점: Li 2026 CrochetBench와 같은 CrochetPARADE DSL을 사용한다. CrochetBench는 이미지→DSL·자연어→DSL을 대규모로 평가하고 실행 가능성이 매우 낮다고 보고한 반면, 이 연구는 109개 소규모 데이터에서 미세조정 후 74% 정확도를 보고한다. 과업(텍스트→DSL 변환 대 프로젝트 전체 생성), 데이터 규모, 정답 판정 방식(수작업 렌더 비교 대 자동 컴파일·DINO)이 달라 수치를 직접 비교하지 않는다.

## 미확인 사항과 후속 작업
- DOI는 PDF에 인쇄되어 있지 않으며 Crossref 기록 대조로 R22에 연결했다. 출판사 랜딩 페이지에서 판본을 최종 확인한다.
- 정확도 판정의 평가자 수와 "expert review"의 의미, 1,500개 이상 비교 대상의 구성(모델·분할별 출력 합계인지)을 확인하지 못했다.
- 그림 7·8의 실물 뜨개를 누가 어떤 기준으로 수행했는지 보고 없음.
- 미세조정 하이퍼파라미터·실행 환경 미보고.
