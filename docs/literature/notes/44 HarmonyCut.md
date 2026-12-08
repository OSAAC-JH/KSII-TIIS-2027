# HarmonyCut: Supporting Creative Chinese Paper-cutting Design with Form and Connotation Harmony

**2026-12-09 OneDrive 사본:** `references/HarmonyCut - Supporting Creative Chinese Paper-cutting Design.pdf`. 공개 원문 PDF. [확보 출처](https://wanghchen.github.io/publications/papercutting/harmonycut.pdf). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Huanchen Wang, Tianrun Qiu, Jiaping Li, Zhicong Lu, Yuxin Ma. *Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems*, Art. 661, pp. 1–22, ACM, 2025. [출판 DOI](https://doi.org/10.1145/3706598.3714159) · [확인한 원문](https://wanghchen.github.io/publications/papercutting/harmonycut.pdf)

저자 공개 ACM 학회 양식 PDF. 2026-12-07 웹에서 원문 중 아래 방법·결과 위치를 대조했다. 확인 범위는 표의 주장에 대응하는 본문과 해당 그림·표 설명이다.

## 핵심 요약

사용자 16명이 HarmonyCut과 일반 생성 도구로 종이오리기 도안을 설계했다. 전지 전문가 3명이 별도로 평가했다. 비교 조건은 GLM-4와 DALL-E 3의 공식 웹 인터페이스였다.

도안의 상징과 구도를 평가한 뒤, 칼·가위로 옮기는 단계를 후속 과제로 남겼다. **해석 범위.** 설계 단계로 범위가 제한된다. 실제 종이가 끊어지거나 의도한 형상을 유지하는지에 관한 근거로 쓸 수 없다.

## 연구 질문과의 관련성

- RQ1 관찰·표현 — 제작자 의도와 종이오리기 지식 및 참조 도안이 생성과 편집을 뒷받침한다.
- RQ2 피드백·판단 — 상징·구도에 관한 편집을 사용자가 수행한다. 실제 절단 중 교정은 확인되지 않는다.
- RQ3 수행·학습 — 지원 중 사용자·전문가 평가이며 독립 종이오리기 검사는 확인되지 않는다.

## 인용 근거

| ID | 활용할 주장 | 확인한 원문 위치 | 확인 상태와 해석 조건 |
|---|---|---|---|
| E01 | 공예 지식을 담은 도구는 도안의 상징을 탐색하고 구도 요소를 직접 수정하도록 지원했다. 사용자들은 비교 도구보다 편집 통제와 참조 탐색을 높게 평가했다. | §7 도입, §§7.1, 7.3.2–7.3.3 | 원문 해당 대목 확인. 도구 묶음 간 비교로 개별 모델이나 공예 지식만의 효과를 분리하지 않았다. |
| E02 | 프로토타입은 단색 2D 도안을 산출한다. 실제 칼이나 가위로 완성하는 제작 단계는 향후 연구로 제시했다. | §8.3 마지막 문단 | 원문 해당 대목 확인. 설계 품질은 절단 성공률과 다른 평가 대상이다. |
| E03 | 도안 140점의 주석을 GLM-4에 제공하고 DALL-E 3로 참조 이미지를 생성했다. 사용자는 화면에서 모티프를 선택해 도안의 배열을 바꿀 수 있었다. | §6.1, Fig. 2, §6.4, §7 도입. [저자 공개본 PDF p. 12](https://wanghchen.github.io/publications/papercutting/harmonycut.pdf#page=12) | 2026-12-07 원문 재대조. 비교 조건에서도 동일한 두 모델의 공식 웹 인터페이스를 사용했다. 주석 140점은 검색에 쓴 701점의 하위 집합이다. |

## 직접 인용 후보

없음. 위 근거는 원문의 요지를 옮긴 것이다.

## 본문 활용 및 연결

이전 장문판 [39], §5.2. 공예 설계·제작의 핵심 근거로 인용했다.

> HarmonyCut let participants refine the composition and cultural meaning of a monochrome paper-cutting design. Its evaluation ended before cutting.

## 미확인 사항과 후속 작업

§6.4에서 Flask 백엔드의 GLM-4 API 연동을 확인했다. 공방의 네트워크 상태에 따른 지연과 서비스 중단 시 작업 가능 여부는 미확인이다.
