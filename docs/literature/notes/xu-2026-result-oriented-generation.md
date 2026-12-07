# xu-2026-result-oriented-generation Result-Oriented Generation Meets Process-Oriented Creation: Understanding the Tension Between Generative AI and Craft Practice

## 식별 및 접근
- 저자 / 연도 / 출판처: Haiqing Xu, Jing Li, Naixin Hou, Xianghua (Sharon) Ding, Guanhong Liu / LaTeX 원고에는 날짜가 없다(윤리 승인 번호 tjdxsr2026049로 보아 2026년 원고로 추정해 슬러그 연도를 2026으로 둠) / 원고에는 학술지명이 없다.
- DOI / URL: LaTeX 소스(`sample-authordraft.tex`, 각 절 파일, `08_endmatter.tex`)에 DOI가 없다. 제목과 저자 5명의 이름·순서는 `data/crossref_check.json` R09(10.1080/10447318.2026.2732483, *International Journal of Human–Computer Interaction*, pp. 1–24, 2026-09-14)와 정확히 일치한다. 작업 규칙상 원문에서 DOI를 확인하지 못했고 출판본과의 판본 일치도 확인하지 못했으므로 R 번호 대신 슬러그로 두었다. **통합 문헌 목록의 R09 후보이며, 출판본 대조 후 병합 여부를 결정해야 한다.**
- 원문 파일: [Result-Oriented Generation Meets Process-Oriented Creation Understanding the Tension Between Generative AI and Craft Practice.zip](../../../references/Result-Oriented%20Generation%20Meets%20Process-Oriented%20Creation%20Understanding%20the%20Tension%20Between%20Generative%20AI%20and%20Craft%20Practice.zip)
- 버전: 저자 LaTeX 원고(acmart `acmsmall, nonacm`, `\setcopyright{none}`). 사의에 익명 심사자가 언급되고 Taylor & Francis식 종결부(Funding, Disclosure of interest, CRediT, Data availability)가 있어 심사 후 수정본으로 보이나 확정할 수 없다. 출판본과 문장·수치가 다를 수 있다.
- 확인 범위: 03_Method, 04_Finding, 05_Discussion, 06_Limitation, 07_Conclusion, 08_endmatter 전체와 01_intro의 연구 질문·기여 부분, 그림 `process3.jpg`. 02_related_work는 절 제목만 확인.
- 읽기 방법과 제약: ZIP을 작업 폴더의 빈 디렉터리에 풀어 `.tex`를 직접 읽었다(주석 줄 제외). 조판 PDF가 없어 쪽 번호가 없으므로 위치는 절 이름과 파일명으로 적는다. `\input{content/...}`·`figures/` 경로가 ZIP 구조와 달라 그대로 조판되지 않는다. 확인 상태 "LaTeX 소스 확인"은 원고 문장을 직접 읽었다는 뜻이며 출판 지면 확인이 아니다.
- 확인일: 2026-12-07

## 핵심 요약
- 연구 목적과 질문: GenAI가 공예 실천가의 창작 과정에 어떻게 들어오는지, 체화된 제작에서 무엇을 지원하거나 놓치는지, 실천가가 그 역할과 경계를 어떻게 협상하는지 묻는다(§Introduction, 01_intro.tex).
- 문헌 유형, 방법 및 맥락: 두 단계 정성 연구. 1단계: 공예 실천가 16명(P1–P16) 온라인 반구조화 회고 면담(약 60분). 2단계: 12명(P17–P28)이 2주 동안 온라인 공예 워크숍에서 각자 고른 새 과제를 GenAI와 수행하고 일일 창작 일기, 과정 추적 설문, 사진·채팅 기록·스크린샷을 제출한 뒤 사후 면담을 했다(§Method, 03_Method.tex). 분야: 섬유, 도자, 목공, 머리카락 자수, 램프워킹(유리), 칠보, 홀치기염색, 크로셰 등. 사용 도구(표): ChatGPT, MidJourney, Doubao, Jimeng, Kling AI, Yuanbao, DeepSeek. 자료: 면담 28건(약 26시간, 155,332단어), 일기 약 48건, 초기 코드 354개. 3인이 반복 코딩하는 주제 분석.
- 주요 결과: GenAI의 결과 지향(완성 상태 출력)과 공예의 과정 논리 사이의 부분적 불일치. 두 기제로 시간적 숙성(temporal incubation)과 불완전성 전환(imperfection transformation)을 제시한다(§Findings). 연속 조작이 필요한 공정(램프워킹 조립, 물레 성형)에서는 작업 중 GenAI와 상호작용할 수 없어, 한 번 만들고 결과를 본 뒤 다음 시도 전에 묻는 방식을 택한 참가자가 있었다. 완성 상태 참조 이미지가 이후 수작업의 암묵적 기준이 될 수 있다는 우려가 보고되었다. 저자는 GenAI를 '과정 동반자(process companion)'로 두는 Human–GenAI 공동창작 틀(인간 판단, 재료 저항, 행동/피드백)을 제안한다(§Discussion).
- 한계와 적용 범위: 저자 명시(§Limitation, 06_Limitation.tex): 이미 GenAI를 쓰거나 시도할 의향이 있는 표본, 워크숍이 공예 실천의 제한된 단면, 단계별 GenAI 사용을 권장한 지시의 점화(priming) 효과. 저자는 제안한 틀이 이 맥락에 근거한 설계 틀이지 GenAI가 보편적으로 그렇게 작동한다는 증거가 아니라고 밝혔다. 분석자 관찰: 결과는 자기 보고·일기·면담에 근거하며 완성물 품질이나 기술 습득을 측정하지 않았다. 도구 버전·사용 날짜·응답 지연은 측정되지 않았다(참가자의 '기다림·재입력' 서술만 있음).

## 연구 질문과의 관련성
- RQ1 관찰·표현: 직접(부정적 근거 포함). GenAI의 입력은 제작자의 텍스트 프롬프트와 이미지이며 재료 상태를 관찰하지 않는다. 참가자들은 이미지가 한 각도의 외관만 보여 안쪽 꽃잎 색 층 같은 내부 구조를 다루지 못한다고 했다(P19). 연결: 상용 원격 서비스를 썼다고 도구명으로만 보고하며 버전·실행 위치는 보고 없음. 워크숍·면담은 온라인으로 진행했다.
- RQ2 피드백·판단: 직접. 참가자는 GenAI 출력을 수용·수정·거부·무시·중단할 수 있다고 안내받았다(§Procedure). 실현 가능성은 GenAI가 정하지 않고 재료 상호작용으로 시험할 잠정 가설이라는 저자 해석(§Discussion). 생성 설계의 검증은 제작자의 실물 제작과 재료 시험이다. 오류를 교정·은폐·보존하는 결정 사례(P22 번진 염색을 '그라데이션 양말'로 재명명).
- RQ3 수행·학습: 간접. 참가자들은 GenAI의 단계별 지시가 시행착오를 통한 판단 형성을 단순한 절차 따르기로 바꿀 수 있다고 우려했다(P26). 학습 효과는 측정되지 않았다.

## 인용 근거
| ID | 활용할 주장 또는 사실 (패러프레이즈) | 근거 위치 | 확인 상태와 범위 | 주의·맥락 |
|---|---|---|---|---|
| E01 | 28명(1단계 회고 면담 16명, 2단계 2주 온라인 워크숍 12명)이 참여했고, 면담 약 26시간(155,332단어), 일기 약 48건을 3인이 주제 분석해 초기 코드 354개를 도출했다. | §Method: Participants, Procedure and Data Collection, Data Analysis (03_Method.tex) | LaTeX 소스 확인 | 출판본 수치와 대조 필요. |
| E02 | 참가자들은 GenAI 출력을 수용·수정·거부·무시·중단할 수 있다고 명시적으로 안내받았다. 저자는 단계별 사용 권장이 점화 효과를 냈을 수 있다고 한계로 밝혔다. | §Procedure and Data Collection (03_Method.tex); §Limitation (06_Limitation.tex) | LaTeX 소스 확인 | 결정 주체는 제작자. |
| E03 | 램프워킹 조립 중에는 온도 변화로 유리가 깨질 수 있어 멈출 수 없고, 물레 성형 중에는 손을 점토에서 뗄 수 없어 타이핑할 수 없다고 보고되었다. 일부 참가자는 한 번 만든 뒤 결과를 보고 다음 시도 전에 GenAI에 묻는 방식을 택했다(P20, P21). | §Findings: Time Sustains Rhythms of Flow (04_Finding.tex) | LaTeX 소스 확인 | 참가자 보고. 제작 중 피드백의 접근성 한계 근거(4.4·5.1). |
| E04 | 완성 상태 참조 이미지가 이후 제작의 암묵적 기준이 되어 아이디어가 빨리 수렴할 수 있다는 우려가 보고되었다(P9, P18). 원고 그림은 생성된 3면도와 그 수작업 구현을 함께 보여준다. | §Findings: Time Enables Ideas to Emerge (04_Finding.tex), 그림 `fig:tu2`(process3.jpg) | LaTeX 소스와 그림 파일 확인 | 지각된 영향이며 측정된 수렴이 아니다. |
| E05 | GenAI 이미지는 꽃봉오리를 한 각도로만 보여 안팎 꽃잎 색 층을 다루지 못하므로 재료에 색을 시험하며 결정해야 했다(P19). 유리 디자인은 무게 배분과 취성 때문에 구조가 버틸지 먼저 판단해야 한다(P20). | §Findings: Material constraints as Aesthetic Cues (04_Finding.tex) | LaTeX 소스 확인 | 생성 이미지와 제작 가능성의 차이(5.4). |
| E06 | 오류가 다음 반복의 설계 변수가 되거나(P19: GenAI 제안으로 꽃잎 층 수를 조정), 재명명되어 작품에 편입되었다(P22: 번진 염색을 '그라데이션 양말'로). 재료 성질 때문에 원래 계획을 바꾼 사례도 있다(P17: 올 풀림으로 아플리케 대신 자수). | §Findings: Errors as Aesthetic Cues; Material constraints (04_Finding.tex) | LaTeX 소스 확인 | 교정·보존·확장의 결정 사례(5.3). |
| E07 | 저자는 GenAI가 실현 가능성을 직접 결정하지 않으며 재료 상호작용으로 시험할 잠정 가설을 제공한다고 해석하고, 현재 텍스트·화면 기반 시스템은 연속적 손 조작 중 직접 개입에 덜 적합하다고 썼다. | §Discussion: Toward a Human–GenAI Co-Creation Framework (05_Discussion.tex) | LaTeX 소스 확인 | 저자 해석. 틀은 이 연구 맥락의 설계 틀이라고 저자가 한정함. |
| E08 | 참가자는 GenAI가 절차를 안내하면 자신의 사고가 줄고 도구 출력에 의존하기 쉬워진다고 우려했다(P26). | §Findings: Time Builds Expertise (04_Finding.tex) | LaTeX 소스 확인 | 우려이며 학습 측정 결과가 아니다(6.3·7.3). |

## 직접 인용 후보
- 없음(출판본 확인 전에는 원고 문장을 직접 인용하지 않는다).

## 본문 활용 및 연결
- 잠정 제안: 5.1 [핵심] 연속 조작 공정에서 작업 중 조언이 불가능해 '시도 사이' 상담으로 옮겨가는 사례(E03). 5.3 [핵심] 오류의 교정·보존·재명명 결정 주체가 제작자라는 근거(E06). 5.4 [핵심] 생성 이미지가 내부 구조·구조적 안정성을 다루지 못해 재료 시험이 필요한 사례(E05). 4.5 GenAI가 관찰하지 못하는 재료 상태(E03, E05). 7.2 [개념] 과정 동반자 틀과 시간적 숙성·불완전성 전환의 해석(E07; 아웃라인의 [개념] 배정과 일치). 7.3 의존 우려(E08).
- 비교 논점: R01의 물레 성형 실시간 교정과 E03(물레 중 타이핑 불가)을 대비하되 인터페이스 차이(MR 오버레이 vs 텍스트·화면)를 밝힌다. Min의 흔적 보존, R07·R17·R18·R19의 생성 설계 검증과 연결한다.

## 미확인 사항과 후속 작업
- 출판본(IJHCI, DOI 10.1080/10447318.2026.2732483) 확보 후 제목·저자·수치(28명, 354 코드, 155,332단어)·절 구성을 대조하고 R09로 병합할지 결정한다.
- 02_related_work.tex 본문과 teaser 그림(1.jpg)은 확인하지 않았다.
- 워크숍 결과물의 품질 평가는 원고에 없다.
