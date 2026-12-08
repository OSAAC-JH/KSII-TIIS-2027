# Artists’ Views on Robotics Involvement in Painting Productions: A Longitudinal Investigation of Human–Robot Artistic Collaboration in Abstract Painting

**2026-12-09 OneDrive 사본:** `references/Artists Views on Robotics Involvement in Painting Productions - author manuscript.pdf`. 저자 연구실 공개 출판 전 페이지 판본. [확보 출처](https://robotdesign.studio/publications/101.pdf). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Francesca Cocchella, Nilay Roy Choudhury, Eric Chen, Patrícia Alves-Oliveira. *IEEE Robotics & Automation Magazine*, vol. 33, no. 3, pp. 6–16, 2026. [출판 DOI](https://doi.org/10.1109/MRA.2026.3693128) · [권호 목차](https://dblp.org/db/journals/ram/ram33.html) · [확인한 원문](https://robotdesign.studio/publications/101.pdf)

저자 연구실이 공개한 IEEE 출판용 원문. 열람본은 최종 쪽수 확정 전. 2026-12-07 웹에서 원문 중 아래 방법·결과 위치를 대조했다. 확인 범위는 표의 주장에 대응하는 본문과 해당 그림·표 설명이다.

## 핵심 요약

추상화가 8명이 3주 동안 각각 인간 파트너와 세 번, 이어서 로봇과 세 번 그림을 그렸다. 여섯 세션이 끝난 뒤 반구조화 면담을 했다.

화가의 즉흥 대응과 로봇의 사전 생성 붓질을 같은 세션 안에서 구분할 수 있다. **해석 범위.** 한 작가가 두 조건을 모두 경험했다. 조건별 순서와 파트너에 대한 반응을 분리하기 어렵다.

## 연구 질문과의 관련성

- RQ1 관찰·표현 — 계획 단계의 목표 이미지와 세션 중 실제 캔버스 상태가 다른 정보다.
- RQ2 피드백·판단 — 같은 공간에서 붓질하는 두 주체 중 화가가 로봇의 움직임을 해석하고 대응했다.
- RQ3 수행·학습 — 반복 세션의 경험을 조사했다. 독립 수행의 전후 변화나 유지 검사는 확인되지 않는다.

## 인용 근거

| ID | 활용할 주장 | 확인한 원문 위치 | 확인 상태와 해석 조건 |
|---|---|---|---|
| E01 | 연구진은 InstructPix2Pix 및 FRIDA로 획을 미리 산출해 저장한 뒤 참여자별 실험에서 재생했다. | “Stroke Generation and Management” | 원문 해당 대목 확인. 현장 캔버스 변화에 대응하여 온라인으로 획을 재생성한 조건이 아니다. |
| E02 | 작가들은 로봇의 반복적인 움직임과 그 제약에 대응해 즉흥적으로 작업한 경험을 설명했다. 조건 순서는 모두 인간–인간, 인간–로봇이었다. | “Study Method”의 참가자·절차, “Results”의 painting techniques, Discussion | 원문 해당 대목 확인. 질적 면담 결과다. 고정된 조건 순서가 경험에 영향을 미쳤을 수 있다. |
| E03 | InstructPix2Pix가 만든 목표 이미지를 FRIDA가 붓질 궤적으로 변환했다. 원·사각형·삼각형의 각 세션에는 사전에 준비한 획 330개가 있었고, 실험에서는 같은 시퀀스를 여러 작가에게 재생했다. 작가는 음성으로 시작하거나 일시 정지할 수 있었다. | 저자 공개본 PDF pp. 3, 5, “State Machine Architecture”, [“Stroke Generation and Management”](https://robotdesign.studio/publications/101.pdf#page=5) | 2026-12-07 원문 재대조. 실행 개시와 일시 정지는 작가가 다뤘고 세션 중 보탠 붓자국에 따라 궤적을 다시 만들지는 않았다. |

## 직접 인용 후보

없음. 위 근거는 원문의 요지를 옮긴 것이다.

## 본문 활용 및 연결

이전 장문판 [41], §§5.3, 7.5–7.6 및 Fig. 4. 작가의 즉흥 대응과 로봇의 고정된 획 시퀀스를 구분하는 인접 연구다.

> In a three-week painting study, artists improvised around a robot that replayed strokes prepared before each session. The artists’ responses document adaptation even though the robot’s sequence was fixed.

## 미확인 사항과 후속 작업

CoFRIDA 시스템 논문과 별도 실험으로 코딩하고, 후자의 실시간 화면 입력을 이 실험에 전가하지 않는다.
