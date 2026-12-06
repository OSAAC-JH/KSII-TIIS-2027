# KSII-TIIS 2027 원고 이어쓰기 지시문

아래 인용 블록을 새 Codex 세션에 붙여넣어 작업을 이어간다.

> KSII-TIIS-2027 서베이 원고를 이어서 작업해 줘. `OSAAC-JH/KSII-TIIS-2027`의 `claude/vibrant-hawking-l3nb7h` 최신 브랜치에서 먼저 `AGENTS.md`와 `docs/manuscript/handoff.md`를 읽어. `AGENTS.md`의 링크를 따라 공식 TIIS 양식, 아웃라인, 기존 초안, 원문 근거와 인용번호를 확인해. 작업 지시가 따로 없으면 이어쓰기 문서의 다음 작업부터 진행하고 변경은 지정 브랜치에 반영해.

## 현재 원고 상태

- 잠정 제목은 *Internet-Connected Generative AI for Human Making in Craft: A Critical Review of In-Process Feedback and Learning*이다. 세 연구 질문은 관찰·표현, 피드백·제작자 판단, 수행·학습이다.
- [Introduction](S1-introduction.md)은 연구 동기와 세 RQ를 제시한다. [Analytical Framework](S2-analytical-framework.md)는 도입 문단과 2.1 제작 중 피드백과 정보 출처, 2.2 인터넷 연결의 기능, 2.3 Fig. 1 분석 틀로 마무리했다(2026-12-07). 각 소절은 해당 RQ로 끝난다.
- [Review Methodology](S3-review-methodology.md)는 3.1 리뷰 설계와 문헌 역할(Table 1), 3.2 자료 식별, 3.3 선별·포함 기준, 3.4 추출·코딩, 3.5 종합으로 재구성했다. 포함 기준과 제작 중 피드백 코딩 기준은 [§3.3](S3-review-methodology.md#33-screening-and-eligibility)에 있다.
- 2026-12-07 `sciwrite-prose`로 Section 2·3의 구조와 문장을 검토해 반영했다(문단 분리, 능동태, 용어를 guidance로 통일, 원고 본문의 내부 ID R12 제거). 같은 날 절별 파일명을 `S1-introduction.md`, `S2-analytical-framework.md`, `S3-review-methodology.md`로 바꿨다.
- 2026-12-07 [아웃라인](submission-outline.md)의 S4–S8을 S1–S3에 맞춰 다시 짰다. 절 제목을 RQ 라벨에 맞추고, 설계 단계 연구의 자리(5.4), 네트워크 기능 소절(4.4), 사례별 잠정 역할 표시([핵심]/[인접]/[개념])를 넣었다. 5절의 중심 대비는 R01과 Min이며 Hou는 인접 비교다. §3.5도 같은 기준으로 고쳤다. 같은 날 S3.4도 4.3에 맞춰 정보 출처(현재 측정, 전문가 기록, 제작자 입력)와 도출 표현(시뮬레이션, 모델 추론, 생성 설계)을 따로 코딩하도록 고쳤고, §3.5의 RQ1 비교에 도출 표현을 넣었다.
- 원고 인용은 Introduction의 [1]–[10]과 Section 3의 SWiM 지침 [11]이다. Section 2는 신규 문헌 없이 [6], [7], [9], [10]을 재인용한다. Section 2에 신규 문헌을 넣으면 [11]보다 먼저 등장하므로 [11] 이후 번호를 함께 갱신해야 한다. R03, R06, Hou, R05는 근거 노트와 함께 [통합 문헌 목록](reference-inventory.md)에 있다. 다음 신규 인용은 [12]부터 원고의 첫 등장 순서로 배정한다.
- Section 2의 [Fig. 1 HTML](figures/craft-feedback-framework.html)과 [삽입용 SVG](figures/craft-feedback-framework.svg)는 사례를 분석하는 개념 틀이다. Fig. 1은 연구 결과, 시스템 평가, 검색·선별 건수를 표시하지 않는다.
- Section 3에는 시드 30건, Crossref·출판사 대조, 원문 확보 추적과 선별·추출·종합 계획을 출판용 표현으로 썼다. 내부 표현(저장소, 문헌 목록, 제안서, R12, 미확보 2건)은 본문에서 뺐다(2026-12-07). 데이터베이스 검색·선별과 2인 코딩 파일럿의 실행 기록은 아직 없다. 실행 후 §3.2–§3.4를 과거 시제로 바꾸고 건수를 채운다. 원문 미확보 시드는 R14와 R23이다. Table 1은 역할 정의만 담고 개별 문헌을 배정하지 않는다.
- 2026-12-06 OneDrive 재대조에서 R14 (woodworking flipped classroom)와 R23 (sewing sequence planning)의 원문은 아직 확인되지 않았다. Min [9]과 비교 후보 Hou는 SIGraDi 2026 학회 프로그램 원문을 확보했다. 두 문헌의 최종 DOI와 논문집 쪽수 확인이 남아 있다. 문헌별 결정과 원문 접근 상태는 [통합 문헌 목록](reference-inventory.md)에 둔다.
- 제공된 [두 TIIS Word 양식](tiis-template-notes.md)은 확인했다. 안내문의 용지 크기와 DOCX의 실제 페이지 설정 차이는 제출 전에 해소한다.

## 새 세션에서 이어서 할 일

1. 제안서 v3의 ACM Digital Library, IEEE Xplore, Scopus, Web of Science 계획을 기준으로 데이터베이스별 검색식과 기간을 확정한다. 검색을 실행하면서 실행일, 검색식, 필터, 반환 건수와 인용 추적 출처를 저장한다. 접근하지 못한 데이터베이스의 상태도 기록한다.
2. 중복 제거와 제목·초록, 원문 선별을 기록한다. §3.3의 기준을 적용하고 원문 배제 사유와 미확보 상태를 구분한다. R14와 R23의 접근 상태를 다시 확인하고 통합 문헌 목록을 갱신한다.
3. 제안서 v3의 시드 사례 6건에 대한 2인 코딩 파일럿을 진행할 때 코딩 차이, 합의 내용, 코드북 수정을 기록한다. 확인된 검색·선별·파일럿 기록으로 §3.2–§3.4의 계획 서술을 실행 서술로 바꾸고, 선별 결과에 따라 Table 1의 문헌별 역할을 배정한다. 실제 선별 건수가 확보되면 검색 흐름도를 작성한다.
4. 원문 근거와 평가 조건을 확인한 뒤 아웃라인의 4–6절 소절 구조에 따라 `S4-observation-and-representation.md`, `S5-feedback-and-judgment.md`, `S6-performance-and-learning.md`를 작성한다. 잠정 역할은 선별 결과로 확정한다. R03, R06, Hou, R05의 활용 여부와 첫 인용번호는 해당 절에서 확정한다. 문헌 종합을 마친 뒤 초록과 결론을 작성한다.
