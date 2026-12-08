# RoPotter: Toward Robotic Pottery and Deformable Object Manipulation with Structural Priors

**2026-12-09 OneDrive 사본:** `references/RoPotter - Toward Robotic Pottery.pdf`. 공개 원문 PDF. [확보 출처](https://robot-pottery.github.io/static/pdfs/2024_IEEE_Pottery_Robot.pdf). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Uksang Yoo, Adam Hung, Jonathan Francis, Jean Oh, Jeffrey Ichnowski. IEEE-RAS International Conference on Humanoid Robots (Humanoids), pp. 843–850. [출판 DOI](https://doi.org/10.1109/HUMANOIDS58906.2024.10769600) · [확인한 원문](https://robot-pottery.github.io/static/pdfs/2024_IEEE_Pottery_Robot.pdf)

저자 프로젝트의 IEEE 학회 양식 PDF. 2026-12-07 웹에서 원문 중 아래 방법·결과 위치를 대조했다. 확인 범위는 표의 주장에 대응하는 본문과 해당 그림·표 설명이다.

## 핵심 요약

시연을 이용해 로봇의 성형 정책을 학습시켰다. 상부와 측면의 RGB-D 관측, 점토 형상 표현, 확산 정책을 결합해 넓은 그릇과 높은 그릇을 다른 점토 질량에서 성형했다.

두 깊이 카메라와 물레의 회전 특성으로 그릇 형상을 추정하고 로봇을 제어했다. **해석 범위.** 대상은 두 가지 그릇 형상이다. 연구 자체가 형상 거리 지표의 이상점 민감성과 미세 형상 손실을 논의한다.

## 연구 질문과의 관련성

- RQ1 관찰·표현 — 카메라의 부분 관측을 물레의 회전 구조로 보완한다.
- RQ2 피드백·판단 — 출력은 로봇의 다음 동작이다. 제작자에게 어느 시점에 어떤 조언을 주는지를 시험하지 않았다.
- RQ3 수행·학습 — 시연 그릇과 로봇 그릇의 형상 차이를 평가했다. 인간의 학습량은 평가 대상이 아니다.

## 인용 근거

| ID | 활용할 주장 | 확인한 원문 위치 | 확인 상태와 해석 조건 |
|---|---|---|---|
| E01 | 두 카메라는 상부·측면의 부분 점군을 제공하며 물레의 회전 구조를 이용한 형상 추정이 관측을 보완한다. | “Sensor Setup”, “RoPotter-Mesh: Shape Estimation with Structural Priors”, Fig. 1 | 원문 해당 대목 확인. 관측값과 구조적 가정을 적용한 추정값을 구별한다. |
| E02 | 메시 기반 정책의 44.4% 개선은 점토 250 g의 넓은 그릇 과제에서 3D 점군 기준 정책과 비교한 최종 형상 오차에 해당한다. | §VI-D Discussion, Table II | 원문 해당 대목 확인. 350 g 높은 그릇에서 기준 정책이 가장 좋았다. 모든 과제의 평균으로 쓰지 않는다. |

## 직접 인용 후보

없음. 위 근거는 원문의 요지를 옮긴 것이다.

## 본문 활용 및 연결

- §§4.5, 7.6 [36]. 센서 배치와 두 목표 그릇을 저자 원문 Fig. 2 및 물레·평가 절에서 다시 확인했다.

잠정 역할은 **인접 후보 · 로봇 성형**이며 추천 위치는 **§§4.1, 4.5, 7.5**이다. 본문에 사용할 수 있는 영문 문장 초안은 다음과 같다.

> RoPotter used partial depth observations and the rotational structure of wheel throwing to estimate bowl shape and control the robot. The reported endpoint was the geometry of the bowl.

## 미확인 사항과 후속 작업

물레를 배우는 사람에게 피드백을 준 기존 [6]과 비교할 때 관찰 대상, 동작 주체, 결과 변수를 병기한다.
