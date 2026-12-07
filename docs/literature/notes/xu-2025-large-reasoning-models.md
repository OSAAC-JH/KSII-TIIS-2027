# B12 Toward large reasoning models: A survey of reinforced reasoning with large language models

## 식별 및 접근
- 저자 / 연도 / 출판처: Fengli Xu, Qianyue Hao, Chenyang Shao, Zefang Zong, Yu Li 외 (Tsinghua University, HKUST (GZ), Emory University) / 2025 / *Patterns* 6, 101370, 2025-10-10 (Cell Press, Review, 오픈 액세스 CC BY).
- DOI / URL: https://doi.org/10.1016/j.patter.2025.101370 (PDF 1쪽 인쇄 및 PDF 메타데이터 Subject와 일치). 통합 문헌 목록의 추천 링크는 PMC 전문(https://pmc.ncbi.nlm.nih.gov/articles/PMC12546433/)이며, PMC 판과 이 출판사 PDF의 동일성은 링크를 다시 열어 대조하지 않았다.
- 원문 파일: [Toward large reasoning models - A survey of reinforced reasoning with large language models.pdf](../../../references/Toward%20large%20reasoning%20models%20-%20A%20survey%20of%20reinforced%20reasoning%20with%20large%20language%20models.pdf)
- 버전: 출판사(Elsevier/Cell Press) 출판본 PDF, 30쪽. 통합 문헌 목록의 "링크의 논문 식별·출판 상태" 질문에 대해: 로컬 파일은 *Patterns* 출판본이며 DOI가 인쇄되어 있다. 같은 제목의 arXiv 프리프린트 존재 여부와 차이는 미확인.
- 확인 범위: 일부. Bigger Picture·Summary·Introduction(PDF 1–2쪽), test-time 탐색과 기술 요약 절 일부(PDF 11쪽), Evaluation benchmarks 말미·Discussion·Conclusion(PDF 22–24쪽). 데이터 구성·강화학습·오픈소스 모델 절(PDF 3–21쪽)은 제목·표 캡션 수준.
- 읽기 방법과 제약: `pdftotext -layout -enc UTF-8` 추출. PDF 1·2·22·23쪽 지면 확인. 인쇄 쪽 = PDF 쪽(1–30).
- 확인일: 2026-12-07

## 핵심 요약
- 연구 목적과 질문: 강화학습 기반 사후학습과 test-time 확장을 결합해 LLM 추론을 강화하는 "large reasoning models(LRMs)" 연구를 정리한다.
- 문헌 유형, 방법 및 맥락: 서술형 서베이(Review). 체계적 검색 절차·선별 건수는 보고되지 않음(전문 검색에서 해당 서술 없음). 데이터 구성(사람 주석→LLM 자동화), 학습(지도 미세조정→강화 미세조정, 과정 보상모델 PRM), test-time 확장(CoT→PRM 유도 탐색), 오픈소스 프로젝트, 벤치마크를 다룬다.
- 주요 결과: 새 실험은 없다. 저자들은 공식 모델 보고서의 점수를 o1-mini 대비 상대 성능으로 정규화해, 200B–671B 모델들이 비슷한 성능을 보이므로 최근 추론 향상은 모델 규모보다 사후학습·추론 전략에서 온다고 해석한다(그림 8). 수학·코드 벤치마크의 포화를 지적하고 더 동적·실제적 평가가 필요하다고 본다.
- 한계와 적용 범위: [저자 명시] o1의 공학적 세부는 알려지지 않음, 느린 사고에 대한 이론 분석 부재, LLM 평가자의 프롬프트 민감성과 편향, 벤치마크 포화(PDF 22–23쪽). [분석자 관찰] 그림 8은 공식 보고 수치와 "커뮤니티 합의"로 추정한 파라미터 규모에 기반하므로 독립 검증 수치가 아니다. 다루는 추론은 수학·코드·과학 문제 중심이며 물리적 작업이나 재료에 관한 추론은 다루지 않는다.

## 연구 질문과의 관련성
- RQ1 관찰·표현: 해당 없음. 텍스트 추론 중심.
- RQ2 피드백·판단: 간접. 사람-AI 협력 추론(사람의 경험·직관과 모델의 대규모 처리의 보완) 전망과 LLM 평가자의 한계(PDF 23쪽)는 판단 주체 논의의 배경 정도로만 쓸 수 있다.
- RQ3 수행·학습: 해당 없음. 모델 벤치마크 성능만 다룸.
- 직접적 근거 없음.

## 인용 근거
| ID | 활용할 주장 또는 사실 (패러프레이즈) | 근거 위치 | 확인 상태와 범위 | 주의·맥락 |
|---|---|---|---|---|
| E01 | 저자들은 중간 추론 단계인 "thought" 개념, 시행착오 탐색으로 고품질 추론 궤적을 찾는 강화학습, 추론 시 더 긴 중간 토큰을 허용하는 test-time 확장의 결합을 large reasoning models로 가는 경로로 정리한다. | PDF 1쪽 Summary, Bigger Picture | 원문 지면 확인 | 저자의 개념 틀. |
| E02 | 과정 보상모델(PRM)은 단계별 보상을 제공해 강화학습을 돕고, test-time에는 중간 thought의 평가·탐색을 이끌어 추론 정확도를 높인다고 저자들은 설명한다; OpenAI o1 시리즈를 이 방향의 이정표로 든다. | PDF 2쪽 Introduction | 원문 지면 확인 | 2차 정리. o1의 내부 방법은 비공개(PDF 23쪽). |
| E03 | 공식 보고 점수를 o1-mini 대비로 정규화한 비교에서 200B–671B 모델들이 비슷한 성능을 보여, 저자들은 최근 추론 향상이 규모보다 사후학습·추론 전략 혁신에서 온다고 해석한다. | PDF 22쪽 "Performance trends and future directions", 그림 8 | 원문 지면 확인 | 공식 보고 수치와 추정 파라미터에 기반한 저자 해석. 독립 측정 아님. |
| E04 | GSM8K·MATH, HumanEval·MBPP 등 수학·코드 벤치마크는 포화되었거나 고급 추론 없이 풀 수 있고, WebArena·WebShop 같은 에이전트 환경도 기본 실행 능력에 의존해, 실제 추론 과제를 반영하는 더 복잡하고 동적인 벤치마크가 필요하다고 저자들은 지적한다. | PDF 22쪽 같은 절 | 원문 지면 확인 | 벤치마크 성능이 실제 과제 능력을 대표하지 않는다는 논점에 사용 가능. |
| E05 | LLM을 평가자로 쓸 때 프롬프트 템플릿에 따른 불일치와 학습 말뭉치에서 물려받은 편향을 다뤄야 하며, 사람의 경험·직관·지혜와 모델의 대규모 처리를 결합하는 사람-AI 협력 추론을 유망한 방향으로 제시한다. | PDF 23쪽 "Downstream applications and open problems" | 원문 지면 확인 | 저자의 전망. 협력 효과는 측정되지 않음. |
| E06 | 저자들은 추론 모델이 도구 사용, 장기 계획, 불확실성 하 의사결정, 다중모달 지각을 갖춘 자율 에이전트로 발전할 수 있다고 전망한다. | PDF 23–24쪽 Conclusion | 23쪽 지면 확인, 24쪽 추출 텍스트 확인 | 전망 진술. |

## 직접 인용 후보
- 없음.

## 본문 활용 및 연결
- 잠정 제안. 역할 [배경].
- Introduction 기술 문단: 강화학습과 test-time 확장으로 추론 모델이 발전했다는 동향 한 문장에 E01·E02를 쓸 수 있다. 동료 심사를 거친 출판본이고 DOI가 있어 B7·B8보다 서지 안정성이 높다.
- 7.5 Discussion 향후 연구: E04(벤치마크 포화와 실제 과제 평가의 필요)를 공예 학습 평가의 필요성과 병치할 수 있으나, 이 문헌은 공예·물리 과제를 다루지 않음을 명시한다. E05는 7.2(제작자 통제)에서 LLM 평가자의 한계를 배경으로 짧게 참조 가능.
- 이 문헌이 뒷받침할 수 없는 것: 실제 재료 물성 이해, 공간·신체 기능, 교육·학습 효과, 사람-AI 협력의 측정된 효과. 그림 8 수치를 독립 검증 결과로 인용하지 않는다.

## 미확인 사항과 후속 작업
- PMC 판(PMC12546433)과 출판사 PDF의 동일성, 관련 arXiv 프리프린트 여부 확인.
- 본문 기술 절(PDF 3–21쪽)의 표 2–6을 인용하려면 정독·지면 확인 필요.
