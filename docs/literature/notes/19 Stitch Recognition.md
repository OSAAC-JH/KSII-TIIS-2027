# A stitch recognition based on ResNet and an attention mechanism for Cantonese Embroidery

**2026-12-09 OneDrive 사본:** `references/A Stitch Recognition for Cantonese Embroidery - author manuscript.pdf`. 출판사 공개 편집 전 원고. [확보 출처](https://www.nature.com/articles/s40494-026-02739-6_reference.pdf). 기존에 확인한 근거 범위는 아래 기록을 따른다.

## 식별 및 접근

Yongsheng Rao, Shanmei Yang, Qixin Zhou, Ying Wang, Bing Hu, Ranran Wang, Maoning Li. npj Heritage Science, 14, Art. 526 (2026). [출판 DOI](https://doi.org/10.1038/s40494-026-02739-6) · [확인한 원문](https://www.nature.com/articles/s40494-026-02739-6_reference.pdf)

출판사 공개 편집 전 원문. 권·논문 번호는 출판사 서지 기준. 2026-12-07 웹에서 원문 중 아래 방법·결과 위치를 대조했다. 확인 범위는 표의 주장에 대응하는 본문과 해당 그림·표 설명이다.

## 핵심 요약

완성 작품 사진 71장에서 분할·검토한 스티치 이미지 6,678개를 만들고 8개 기법을 분류했다. 학습·검증·시험 비율은 8:1:1이었다.

완성 자수 사진을 영역별로 나누고, 각 영역에 사용된 스티치 종류를 분류했다. **해석 범위.** 분할 단위가 같은 작품에서 나온 영역인지 여부가 일반화 해석에 중요하다. 새 작품만으로 구성된 별도 시험셋의 정확도는 확인하지 못했다.

## 연구 질문과의 관련성

- RQ1 관찰·표현 — 현재 제작 동작 대신 완성물에 남은 바늘땀의 시각적 특징을 관찰한다.
- RQ2 피드백·판단 — 작업 중 조언이나 장인의 수정 결정은 이 평가의 대상이 아니다.
- RQ3 수행·학습 — 정확도는 스티치 이미지의 정답 범주와 예측을 비교한 기술 성능이다.

## 인용 근거

| ID | 활용할 주장 | 확인한 원문 위치 | 확인 상태와 해석 조건 |
|---|---|---|---|
| E01 | SAM2로 분할한 영역을 검토·보정하고 SE-ResNet-CE로 스티치 종류를 분류했다. 완성 작품 위에 분류 결과를 색으로 표시했다. | PDF pp. 12–14, 30, Fig. 13 | 원문 해당 대목 확인. 분류 대상은 이미지 질감이다. 스티치를 만든 순서·장력·실수 원인은 관측되지 않는다. |
| E02 | 보고된 분류 정확도는 98.81%다. 원문은 범주별 샘플 추출로 데이터 분할을 기술한다. | PDF pp. 13–14, 25, 시험 결과 및 Table 9 | 원문 해당 대목 확인. 작품 단위 외부 검증 정확도로 바꾸어 쓰지 않는다. |
| E03 | 분류 실험에는 Ubuntu 20.04 서버와 RTX 4090 GPU를 사용했다. | 출판사 편집 전 원문 PDF p. 20, Configuration of the Experimental Environment and Training Parameter | Table 3의 실험 환경 근거다. 공방 배치 위치와 네트워크 사용은 미보고다. |

## 직접 인용 후보

없음. 위 근거는 원문의 요지를 옮긴 것이다.

## 본문 활용 및 연결

- §§4.1, 7.1, 7.6 [16]. 출판사 편집 전 원문 PDF p. 30 “Validation on Cantonese Embroidery Artworks”, Fig. 13에서 SAM2 영역 추출과 별도 신경망의 분류 단계를 다시 확인했다. 공방 간 연합학습은 이 논문의 실험과 별개로 원고가 제안하는 평가다.

잠정 역할은 **인접 후보 · Vision AI**이며 추천 위치는 **§§4.1, 4.5, 6.1**이다. 본문에 사용할 수 있는 영문 문장 초안은 다음과 같다.

> Rao and colleagues classified stitch types in image regions from finished embroidery. The photographed texture records the result of a stitch while leaving the sequence of needle movements unresolved.

## 미확인 사항과 후속 작업

원고에 수치를 쓸 때는 분류 단위·시험 분할을 함께 적고, 출판본에서 페이지 대신 표·그림 번호를 대조한다.
