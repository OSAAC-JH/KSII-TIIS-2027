# Visual Storytelling: An Embodied Companion

**2026-12-09 OneDrive 사본:** `references/An Embodied Companion for Visual Storytelling - author manuscript.pdf`. Goldsmiths 기관 공개 원고. [확보 출처](https://research.gold.ac.uk/id/eprint/40901/1/An_embodied_companion_for_visual_storytelling.pdf). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Patrick Tresset, Markus Wulfmeier. *IEEE Robotics & Automation Magazine* 33(3), 17–26, 2026. 학술지 제목과 권호는 연구팀 출판 기록으로 확인했다. 2026-12-07 Goldsmiths 기관 공개 전문을 대조했다. 열람본 표지 제목은 *An Embodied Companion for Visual Storytelling*이다. [출판 DOI](https://doi.org/10.1109/MRA.2026.3714296) · [확인한 원문](https://research.gold.ac.uk/id/eprint/40901/1/An_embodied_companion_for_visual_storytelling.pdf) · [연구팀 서지](https://www.doc.gold.ac.uk/eacva/wp/index.php/publications/)

## 핵심 요약

작가가 드로잉에 선을 추가하거나 말을 건네면 Companion이 음성과 그림 상태를 입력받아 도구를 호출하고, 로봇 팔이 종이에 다음 획을 그린다. 작가가 선을 추가했을 때의 카메라 관찰과 작가 개입이 없을 때 쓰는 시뮬레이션이 구별된다. 작업 결과를 도메인 전문가가 평정했다.

## 연구 질문과의 관련성

- RQ1. 실제 종이에 더한 흔적과 이미 내린 명령의 시뮬레이션은 관찰할 수 있는 정보가 다르다.
- RQ2. 작가는 종이와 음성으로 개입하며 모델의 도구 호출은 드로잉 명령으로 실행된다.
- RQ3. 작가 개인의 지연된 기능 습득 대신 전문가가 포트폴리오와 협업 영상을 평가했다.

## 인용 근거

| ID | 주장 | 원문 위치 | 확인 상태와 조건 |
|---|---|---|---|
| E01 | 화면에는 작가가 더한 선의 카메라 영상 또는 시뮬레이션 상태가 들어간다. Gemini API의 함수 호출을 실제 도구 경로로 변환한다. | Fig. 1 및 “The Drawing Agent”, “Perception”, “Interaction Loop” | 기관 원문 본문 확인. 카메라가 모든 획을 계속 검증하는 시스템으로 해석하지 않는다. |
| E02 | 큐레이터 5명, 컬렉터 1명, 로봇을 사용하는 예술가 1명이 포트폴리오와 작업 영상을 보고 예술적 결과를 평가했다. | §V 전문가 평가, “Consensual Assessment Technique” 및 평가 결과 표 | 기관 원문 본문 확인. 평가자는 모두 제1저자의 선행 작업을 알고 있었다. 7명은 초보 학습자 표본이 아니다. |

## 직접 인용 후보

없음.

## 본문 활용 및 연결

§7.6 [58]. 지시를 실행한 뒤 도구 결과를 다시 받아들이는 에이전트의 인접 예술 사례로 쓴다. 기존 공예 시스템과 비교할 때 확인해야 할 것은 제안의 유창성, 사진의 출처, 실제 종이 위에서 어느 주체가 행동했는지다.

## 미확인 사항과 후속 작업

기관본과 최종 IEEE 조판본의 문장·쪽수별 일치는 확인하지 않았다. 전문가 평정에서 초보자의 독립 드로잉 수행이나 지연 학습을 추론하지 않는다.
