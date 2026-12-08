# CoFRIDA: Self-Supervised Fine-Tuning for Human-Robot Co-Painting

**2026-12-09 OneDrive 사본:** `references/CoFRIDA - Self-Supervised Fine-Tuning - arXiv v1.pdf`. arXiv v1 저자 원고. [확보 출처](https://arxiv.org/pdf/2402.13442v1). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Peter Schaldenbrand, Gaurav Parmar, Jun-Yan Zhu, James McCann, Jean Oh. IEEE International Conference on Robotics and Automation (ICRA), pp. 2296–2302. [출판 DOI](https://doi.org/10.1109/ICRA57147.2024.10610618) · [확인한 원문](https://arxiv.org/html/2402.13442v1)

arXiv:2402.13442v1 저자 원고. ICRA 출판 서지와 구별. 2026-12-07 웹에서 원문 중 아래 방법·결과 위치를 대조했다. 확인 범위는 표의 주장에 대응하는 본문과 해당 그림·표 설명이다.

## 핵심 요약

현재 화면과 텍스트를 이용해 다음 이미지를 생성하고 물리적으로 실행할 획으로 바꾼다. 실물 공동 제작 예시와 별도로, 생성 결과가 문구와 맞는지 온라인에서 비교했다.

기존 캔버스와 텍스트 지시에서 로봇이 보탤 획을 계획한다. 온라인 평가자는 모의 드로잉을 봤다. **해석 범위.** 저자는 대규모 비교에서 실물 대신 시뮬레이션을 썼다고 명시한다. 공동 작업 자체의 교육 효과는 검증 범위 밖이다.

## 연구 질문과의 관련성

- RQ1 관찰·표현 — 현재 화면과 언어로 제시한 목표가 입력이다.
- RQ2 피드백·판단 — 시스템이 물리적으로 실행할 획을 제안·추가한다. 이 동작과 사람에 대한 조언을 구분한다.
- RQ3 수행·학습 — 평가 결과는 문구와 이미지의 일치 및 기술적 실행 가능성에 해당한다.

## 인용 근거

| ID | 활용할 주장 | 확인한 원문 위치 | 확인 상태와 해석 조건 |
|---|---|---|---|
| E01 | 기존 흔적을 담은 화면과 언어 지시가 다음 이미지의 입력이다. 실물 예시에는 마커와 수채가 있다. | §III, Fig. 3 및 §V-D, Fig. 7 | 원문 해당 대목 확인. 실물 예시와 여러 차례의 수정 시뮬레이션(§V-B)을 구별한다. |
| E02 | 24명의 온라인 평가자가 부분 스케치에서 이어 그린 모의 이미지와 텍스트의 일치도를 비교했다. | §IV-C, §V-A, Fig. 6 | 원문 해당 대목 확인. 24명은 로봇과 직접 그린 참여자 수가 아니다. |

## 직접 인용 후보

없음. 위 근거는 원문의 요지를 옮긴 것이다.

## 본문 활용 및 연결

- §§5.3, 7.6 [42]. 저자 원고 §III, §§V-A, V-D 및 Fig. 7에서 텍스트 지시·기존 화면, 실물 시연과 모의 드로잉 평가의 구분을 다시 확인했다.

잠정 역할은 **인접 후보 · 회화**이며 추천 위치는 **§§4.1, 5.1, 6.1**이다. 본문에 사용할 수 있는 영문 문장 초안은 다음과 같다.

> CoFRIDA uses marks already on the canvas and a text instruction to plan additions. Its online raters judged simulated drawings, while separate demonstrations documented physical co-painting.

## 미확인 사항과 후속 작업

세부 수치 인용 전 ICRA 조판본과 대조한다. Cocchella 등의 후속 실험은 같은 계열의 도구를 다른 방식으로 운용했다.
