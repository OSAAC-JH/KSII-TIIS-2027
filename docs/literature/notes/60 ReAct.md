# ReAct: Synergizing Reasoning and Acting in Language Models

**2026-12-09 OneDrive 사본:** `references/ReAct - Synergizing Reasoning and Acting in Language Models.pdf`. arXiv 사본, ICLR 2023 논문 표기. [확보 출처](https://arxiv.org/pdf/2210.03629). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao. ICLR 2023 학회 논문. 2026-12-07 학회 원문의 방법과 평가 환경을 확인했다. [학회 레코드](https://openreview.net/forum?id=WE_vluYUL-X) · [확인한 학회 원문](https://openreview.net/pdf?id=WE_vluYUL-X#page=1)

## 핵심 요약

모델이 질문에 답하거나 과제를 수행하면서 외부 도구를 선택하고, 반환된 관찰을 다음 선택에 쓰는 방식을 실험했다. 지식 과제에서는 Wikipedia를 조회했다. 상호작용 과제에는 텍스트 환경 ALFWorld와 쇼핑 환경 WebShop을 사용했다. 실제 재료를 조작하거나 제작자의 학습 성과를 평가한 실험은 없다.

## 연구 질문과의 관련성

- RQ1. 모델이 어떤 정보를 더 얻을지 선택할 수 있다는 기술적 배경이다.
- RQ2. 도구 선택·관찰·다음 행동이라는 단계가 분석 대상이다. 제작자에게 교정 권한을 부여하는 방식은 별도 설계다.
- RQ3. 벤치마크의 과제 성공은 모델 수행에 관한 지표다.

## 인용 근거

| ID | 주장 | 원문 위치 | 확인 상태와 조건 |
|---|---|---|---|
| E01 | 에이전트는 행동의 결과로 받은 관찰을 다음 행동 결정에 활용할 수 있다. | §2, Fig. 1 | 학회 본문 확인. 언어 모델과 외부 환경 간 상호작용에 대한 방법이다. |
| E02 | 지식 과제에서 Wikipedia를 검색했고, 순차 행동 과제를 ALFWorld·WebShop에서 시험했다. | §§3.1, 4.1 | 학회 본문 확인. 물리 공예로의 전이를 시험하지 않았다. |

## 직접 인용 후보

없음.

## 본문 활용 및 연결

§7.6 [57]의 방법론 근거. 유리불기 시스템 [7]의 검색을 설명할 때에는 그 연구가 실제로 보고한 두 단계 검색을 따른다. [58]의 도구 호출 또한 ReAct를 그대로 구현했다는 의미로 해석하지 않는다.

## 미확인 사항과 후속 작업

이 논문이 공예 현장의 상태 오진율이나 교육 효과에 미치는 영향은 해당 없음.
