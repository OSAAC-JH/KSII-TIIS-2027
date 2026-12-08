# Cogcues: Shifting Perception through Interactive Projected Cues in Still Life Drawing

## 식별 및 접근

Bijisa Pyakurel, Shreyosi Endow, Carlos Donjuan, Cesar Torres. ACM Creativity and Cognition (C&C ’23), pp. 171–184. [출판 DOI](https://doi.org/10.1145/3591196.3593332) · [확인한 원문](https://hybridatelier.uta.edu/uploads/project/paper/75/pyakurel2023.pdf)

2026-12-09 OneDrive에서 저자가 보관한 원문 PDF (`references/Cogcues - Shifting Perception through Interactive Projected Cues in Still Life Drawing.pdf`, OneDrive 전용)의 첫 페이지 제목·저자·DOI를 이 항목과 대조했다. 저자 연구실 공개 ACM 학회 양식 전문. 2026-12-07 웹에서 원문 중 아래 방법·결과 위치를 대조했다. 확인 범위는 표의 주장에 대응하는 본문과 해당 그림·표 설명이다.

## 핵심 요약

초급·중급 소묘 참여자 12명이 실물 마네킹을 네 가지 조건에서 종이에 그렸다. 격자·명암 반전·스포트라이트를 대상에 투사한 세 조건과 무투사 조건으로 48점의 작품을 얻었다.

같은 마네킹을 조명 단서 세 조건과 무투사 조건에서 그려 즉시 수행을 비교했다. **해석 범위.** 한 정물과 단기간 과제로, 다른 대상이나 장기 유지로의 전이는 확인되지 않는다.

## 연구 질문과의 관련성

- RQ1 관찰·표현 — 정물에 투사할 정보를 계산한다. 자율적인 회화 생성 모델의 사례로 쓰지 않는다.
- RQ2 피드백·판단 — 사용자가 대상에서 관찰할 부분을 도와주는 단서다.
- RQ3 수행·학습 — 단서 제시 중 그림과 무투사 조건의 그림을 비교했다. 후속 시점의 독립 제작은 평가하지 않았다.

## 인용 근거

| ID | 활용할 주장 | 확인한 원문 위치 | 확인 상태와 해석 조건 |
|---|---|---|---|
| E01 | 시각 단서를 정물에 투사하고 작품을 전문가가 평가했다. 무투사 대조를 포함해 한 사람이 네 조건을 모두 경험했다. | §5.3 “Study Task”, §5 말미, Figs. 5–6 | 원문 해당 대목 확인. 관찰하는 물체에 주는 단서이며 학습자의 획을 판정하는 진단과 다르다. |
| E02 | 저자들은 같은 대상을 반복해서 그린 단기 설계에서 단서의 초기 영향만 평가할 수 있었다고 밝혔다. | §7.4 “Extending LP-SAR Systems” | 원문 해당 대목 확인. 무투사 조건은 지연된 무지원 유지 검사와 다르다. |
| E03 | 깊이 영상의 침식·팽창과 두 임계값으로 관심 대상을 분리했다. OpenCV로 구한 최대 윤곽에 규칙으로 생성한 단서를 정합하고, 사용자는 MIDI 입력으로 단서를 조절했다. | 인쇄 pp. 173–175, “Computer Vision Routine”, Fig. 2, §§4.1–4.3 | 2026-12-07 원문 재확인. 이 구현에서 학습한 인식 모델이나 생성 모델의 사용은 보고하지 않았다. |

## 직접 인용 후보

없음. 위 근거는 원문의 요지를 옮긴 것이다.

## 본문 활용 및 연결

추가 조사 때에는 **§§6.2–6.3의 시각적 단서 비교 후보**로 검토했다. 강의 후반부 AI와 공예·미술의 직접 접점을 중심으로 한 개정에서는 본문 인용을 보류한다. 저자들이 평가한 것은 규칙 기반 영상 처리와 투사 단서가 즉각적인 소묘 수행에 미치는 영향이다. 아래 문장은 평가 설계를 설명하는 경우의 예시다.

> A still-life drawing study compared three projected cues with an unprojected view of the same mannequin. The within-session comparison assessed immediate performance and left delayed retention open.

## 미확인 사항과 후속 작업

한국어 설명의 단서 명칭은 원문 grid, invert, spotlight에 대응한다. 결과 수치 인용 시 Fig. 6의 평정 항목과 하위군을 대조한다.
