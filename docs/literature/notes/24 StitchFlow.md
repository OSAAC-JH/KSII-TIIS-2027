# StitchFlow: Enabling In-Situ Creative Explorations of Crochet Patterns With Stitch Tracking and Process Sharing

**2026-12-09 OneDrive 사본:** `references/StitchFlow - Enabling In-Situ Creative Explorations of Crochet Patterns.pdf`. 공개 원문 PDF. [확보 출처](https://make.kaist.ac.kr/files/2025/Marciniak_StitchFlow_UIST25.pdf). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Zofia Marciniak, Punn Lertjaturaphat, Andrea Bianchi. 38th Annual ACM Symposium on User Interface Software and Technology (UIST ’25), Art. 7, pp. 1–15. [출판 DOI](https://doi.org/10.1145/3746059.3747715) · [저자 연구실 서지](https://make.kaist.ac.kr/publications) · [확인한 원문](https://make.kaist.ac.kr/files/2025/Marciniak_StitchFlow_UIST25.pdf)

KAIST 연구실 공개 ACM 학회 양식 전문. 2026-12-07 웹에서 원문 중 아래 방법·결과 위치를 대조했다. 확인 범위는 표의 주장에 대응하는 본문과 해당 그림·표 설명이다.

## 핵심 요약

코바늘 관성센서와 페달로 동작을 구분하고 랜덤 포리스트로 코 종류를 분류했다. 별도의 설계 과제에서 숙련된 코바늘 사용자 8명이 뜨면서 기록하고 편집했다.

바늘의 움직임은 측정하지만 코 사이의 실 연결은 관례로 추론하며, 제작자가 기록을 고칠 수 있다. **해석 범위.** 분류기의 무작위 동작 샘플 분할은 새로운 사용자를 통째로 제외한 시험과 다르다. 센서에서 직렬 전송하고 파서에 WebSocket으로 보내는 기술만으로 인터넷 의존성을 추정할 수 없다.

## 연구 질문과의 관련성

- RQ1 관찰·표현 — 바늘 동작과 도안 연결 구조를 측정·추정으로 구분하는 직접적인 비교 사례다.
- RQ2 피드백·판단 — 사람은 자동 기록을 고치고 디자인을 바꿀 수 있다.
- RQ3 수행·학습 — 분류기 평가와 8명의 사용자 연구는 서로 다른 평가다. 독립 학습은 측정되지 않았다.

## 인용 근거

| ID | 활용할 주장 | 확인한 원문 위치 | 확인 상태와 해석 조건 |
|---|---|---|---|
| E01 | 바늘의 움직임을 센싱하고 페달로 구간을 표시한다. 도안 그래프에서 코가 어디에 연결되는지는 뜨개 관례로 추론한다. | §§4.1–4.2, Table 1 | 원문 해당 대목 확인. 카메라 인식과 다른 센서이며 연결 구조는 직접 측정값이 아니다. |
| E02 | 참가자들은 도안 기록과 실제 뜨개를 오갔다. 일부는 한 단을 마칠 때 기록을 참고해 다음 단을 계획하거나 형태를 재검토했다. | §§5.2, 5.4.1–5.4.2, Fig. 8 | 원문 해당 대목 확인. 사용자 과제 및 면담에서의 관찰이며 장기 학습 효과가 아니다. |
| E03 | 작업자가 발 페달로 기록 구간을 지정하고, 랜덤 포리스트가 코바늘에 내장된 관성측정장치의 움직임으로 세 가지 코를 분류했다. 작업자는 추정한 도안을 편집할 수 있다. | PDF pp. 6–8, §§4.1–4.3.2, Table 1 | 2026-12-07 원문 재확인. 실물을 다루는 동안의 동작 인식 사례로 쓸 수 있다. 제작 영상, 생성 모델, 자율 로봇 개입은 이 인식 과정에 쓰이지 않았다. |

## 직접 인용 후보

없음. 위 근거는 원문의 요지를 옮긴 것이다.

## 본문 활용 및 연결

이전 장문판 [17], §§4.1, 7.1. 이 절에서 비교하는 인접 연구로 인용했다.

> StitchFlow classifies crochet-hook movements and infers likely connections between stitches. Makers can edit the resulting record as they decide how to continue a piece.

## 미확인 사항과 후속 작업

기존 CrochetBench와 비교할 때 촬영 이미지로 주어진 문제, 실제 뜨는 동안 측정한 동작을 구분한다.
