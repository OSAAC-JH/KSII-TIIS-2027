# GenFODrawing: Supporting Creative Found Object Drawing With Generative AI

**2026-12-09 OneDrive 사본:** `references/GenFODrawing - Supporting Creative Found Object Drawing.pdf`. 공개 원문 PDF. [확보 출처](https://jiayeleng.github.io/static/homepage/papers/GenFODrawing.pdf). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Jiaye Leng, Hui Ye, Pengfei Xu, Miu-Ling Lam, Hongbo Fu. IEEE Transactions on Visualization and Computer Graphics, 32(2), pp. 1978–1992 (2025 온라인 선공개). [출판 DOI](https://doi.org/10.1109/TVCG.2025.3626754) · [확인한 원문](https://jiayeleng.github.io/static/homepage/papers/GenFODrawing.pdf)

저자 공개 전문. 출판 연도·권호는 IEEE 정규호 기준. 2026-12-07 웹에서 원문 중 아래 방법·결과 위치를 대조했다. 확인 범위는 표의 주장에 대응하는 본문과 해당 그림·표 설명이다.

## 핵심 요약

해당 유형의 작품 제작 경험이 없는 대학원생 12명이 잎과 클립을 이용한 참가자 내 비교 및 자유 과제를 수행했다. 평가는 창의성 지원, 통제감 등에 관한 설문과 면담을 포함했다.

잎과 클립에서 구도 아이디어를 얻는 도구로, 비교 조건에서도 참가자 전원이 ChatGPT를 사용했다. **해석 범위.** 연령·교육 배경이 제한된 대학원생 표본이다. Fig. 9는 생성 참조와 참가자의 그림을 함께 보여준다. 참가자가 보고한 구도 통제와 아이디어 탐색 경험에서 무지원 소묘 실력의 변화를 추론할 수 없다.

## 연구 질문과의 관련성

- RQ1 관찰·표현 — 사물의 윤곽·스케치·배치가 결합된 디지털 구도가 입력이다.
- RQ2 피드백·판단 — 사용자가 배치와 표현을 조절한다. 물리적 획을 고치는 절차는 확인되지 않는다.
- RQ3 수행·학습 — 비교 도구도 창작을 지원했다. 무지원 그림 실력에 대한 결론은 근거가 없다.

## 인용 근거

| ID | 활용할 주장 | 확인한 원문 위치 | 확인 상태와 해석 조건 |
|---|---|---|---|
| E01 | 사용자는 스케치와 경계 상자로 구도를 지정해 참조 이미지를 만든다. 저자는 이를 종이에 그릴 때 참고할 수 있도록 연필 스케치로 변환하는 기능도 제시했다. | §4, Fig. 7, §5.3.2 | 원문 해당 대목 확인. 참조 이미지를 생성하는 기능과 실제 종이 위 동작의 관측을 구별한다. |
| E02 | 비교 조건에서 12명 모두 주로 ChatGPT를 사용했다. 전용 도구에서는 아이디어 탐색과 수정에 대한 통제감을 더 높게 평가했다. | §§5.1–5.3, Table 2 | 원문 해당 대목 확인. 자기보고에 기반한 두 지원 방식의 비교다. |
| E03 | 사용자가 업로드한 사진에서 대상물을 선택하면 Segment Anything이 영역을 나눴다. GPT-4o가 시각·언어 처리를, Stable Diffusion v1.5와 ControlNet이 스케치와 배치에 맞춘 참조 이미지 생성을 맡았다. | §4.2, [§4.3, 저자 공개본 PDF p. 7](https://jiayeleng.github.io/static/homepage/papers/GenFODrawing.pdf#page=7), [§5.3, PDF p. 9](https://jiayeleng.github.io/static/homepage/papers/GenFODrawing.pdf#page=9), Fig. 9 | 2026-12-07 원문 재대조. 사진은 시작 입력이고, 사용자가 종이에 획을 그을 때마다 촬영한 영상은 입력에 포함되지 않는다. |

## 직접 인용 후보

없음. 위 근거는 원문의 요지를 옮긴 것이다.

## 본문 활용 및 연결

이전 장문판 [30], §§4.2, 6.1. 이 절에서 비교하는 인접 연구로 인용했다.

> Participants in the found-object drawing study reported greater control over composition with a dedicated tool. All twelve also used ChatGPT in the comparison condition.

## 미확인 사항과 후속 작업

온라인 발행일은 2025년 10월 30일, 정규호는 2026년 2월이다. 서지에는 정규호를 사용한다.
