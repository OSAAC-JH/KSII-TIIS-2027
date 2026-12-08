# SculptDiff: Learning Robotic Clay Sculpting from Humans with Goal Conditioned Diffusion Policy

**2026-12-09 OneDrive 사본:** `references/SculptDiff - Learning Robotic Clay Sculpting - arXiv v1.pdf`. arXiv v1 저자 원고. [확보 출처](https://arxiv.org/pdf/2403.10401v1). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Alison Bartsch, Arvind Car, Charlotte Avra, Amir Barati Farimani. IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2024 pp. 7307–7314. [출판 DOI](https://doi.org/10.1109/IROS58592.2024.10803054) · [확인한 원문](https://arxiv.org/html/2403.10401v1)

arXiv:2403.10401v1 저자 원고. IROS 출판 서지와 구별. 2026-12-07 웹에서 원문 중 아래 방법·결과 위치를 대조했다. 확인 범위는 표의 주장에 대응하는 본문과 해당 그림·표 설명이다.

## 핵심 요약

로봇을 사람이 직접 움직여 X자·직선·원뿔 각각에 대해 시연 10개를 수집했다. 현재와 목표의 3D 점군을 입력으로 확산 정책을 학습하고 목표별·정책별 5회씩 시험했다.

로봇 손이 점토를 가리는 동안 관측을 멈추고, 한 번 집기 전후의 점군을 사용했다. **해석 범위.** 저자는 적은 원시 시연과 점군에서 만든 2D 비교 영상을 설명한다. 영상 조건을 독립 카메라 촬영 실험으로 쓰지 않는다.

## 연구 질문과의 관련성

- RQ1 관찰·표현 — 접촉 전후 점군을 관측하며 접촉 중 상태는 직접 포착하지 않는다.
- RQ2 피드백·판단 — 사람은 학습 시연을 제공하고 실행 정책은 로봇 행동을 정한다.
- RQ3 수행·학습 — 사람이 손으로 만든 목표 형상은 기준값이다. 학습자의 사후 평가는 실시하지 않았다.

## 인용 근거

| ID | 활용할 주장 | 확인한 원문 위치 | 확인 상태와 해석 조건 |
|---|---|---|---|
| E01 | 그리퍼가 점토를 가리는 문제 때문에 한 번의 집기 직전과 직후만 점군을 관측한다. | §III-A, Fig. 3 | 원문 해당 대목 확인. 접촉이 진행되는 동안의 압력·재료 변형을 연속 관측한 사례로 해석하지 않는다. |
| E02 | 여러 목표를 함께 학습한 정책은 직선과 원뿔에는 대응했으나 X자 형상을 만드는 데 어려움을 보였다. 비교 지표는 최종 점군 사이 거리였다. | §IV 도입, §IV-B, Tables I–II | 원문 해당 대목 확인. 세 형상에서 로봇의 수행을 비교했다. |
| E03 | 고정한 점토를 RGB-D 카메라 네 대에서 관찰해 각 점군을 로봇 좌표계에서 합쳤다. 현재 점군, 목표 점군 및 직전 행동을 사용해 다음 일련의 동작을 생성했다. | arXiv v1, §III-A–C, Figs. 2–3 | 2026-12-07 원문 재확인. 별도의 머리 위 카메라 한 대는 실험 영상을 기록했다. §III-A는 힘을 모델에 포함하지 않았다고 명시한다. |

## 직접 인용 후보

없음. 위 근거는 원문의 요지를 옮긴 것이다.

## 본문 활용 및 연결

이전 장문판 [37], §§4.5, 7.1. 이 절에서 비교하는 인접 연구로 인용했다.

> SculptDiff observes clay before and after each grasp because the gripper obscures the contact region. This sets a temporal limit on what the policy can sense during deformation.

## 미확인 사항과 후속 작업

IROS 최종본과 대조한 뒤 숫자나 표 번호를 본문에 넣는다.
