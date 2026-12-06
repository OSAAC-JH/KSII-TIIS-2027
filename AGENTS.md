# KSII-TIIS 2027 원고 작업 지침

## 작업을 시작할 때

- 원고 작업 브랜치는 `claude/vibrant-hawking-l3nb7h`다. GitHub의 최신 브랜치 상태를 기준으로 시작한다. 로컬에 이전 사본이 있으면 편집 전에 대조한다.
- [이어쓰기 지시문과 현재 상태](docs/manuscript/handoff.md), [투고 원고 아웃라인](docs/manuscript/submission-outline.md), [TIIS Word 양식 기준](docs/manuscript/tiis-template-notes.md), [통합 문헌 목록](docs/manuscript/reference-inventory.md)을 먼저 읽는다. 각 절의 기존 초안은 [README](README.md)에 연결되어 있다. 절별 원고 파일은 `docs/manuscript/S<절 번호>-<영문 절 이름>.md` 형식으로 둔다(예: `S1-introduction.md`). 새 절도 같은 형식으로 추가하고, 절 번호가 바뀌면 파일명과 모든 링크를 함께 고친다. 이 파일은 지속적으로 적용할 작업 규칙을 두고, 진행 상태와 다음 작업은 이어쓰기 문서에 둔다.
- OneDrive 작업 폴더는 `D:\OneDrive\ASAAC\출판-202701-TIIS Survey Paper`다. 교수 검토를 받은 `TIIS_Craft_GenAI_Proposal_Draft_v3.docx`는 이 폴더 최상위에 있으며 GitHub에도 사본이 있다. 논문 원문은 OneDrive `references/`, 공식 Word 본문·참고문헌 양식은 `TIIS official/`에서 찾는다. 작업 중 새로 확보한 원문 PDF와 로컬 양식 파일은 사용자가 별도로 요청할 때만 GitHub에 추가한다.

## 원고와 원문 근거

- 원고는 영어로 작성한다. 논문의 범위와 연구 질문은 위 아웃라인에 따르고, 배경에서 문제와 연구 목적을 연결하는 문체는 저자들의 [선행 TIIS 서베이](https://itiis.org/digital-library/106298)에서 참고한다. 참고 논문의 문단 흐름과 문장 밀도를 살리되 원고의 문장은 새로 작성한다. Introduction에서 GenAI 기술 발전과 동향은 약 1–1.5문단으로 압축하고, 물리적 공예의 문제를 짚은 뒤 연구 질문으로 이어간다. 서식은 공식 Word 양식 및 양식 기준 문서에 따른다.
- 서베이 구성에는 `sciwrite-proposals`의 리뷰 지침, 문장 검토에는 `sciwrite-prose`를 사용한다. 이 스킬들의 제안은 저자 지시와 TIIS 형식에 맞춰 적용한다. 다른 환경에서 스킬을 찾기 어려우면 [설치 출처](https://github.com/dvdsosa/scientific-writing-skills)를 확인한다.
- [literature-evidence](.agents/skills/literature-evidence/SKILL.md)를 먼저 읽고, 인용할 주장을 원문의 해당 본문·표·그림에서 확인한다. 문헌별 근거 노트에는 확인한 버전과 페이지·절, 측정 조건과 한계를 기록한다. 접근이 안 되는 문헌은 미확인으로 남긴다. 교수 강의자료는 기술 흐름 파악과 원출처 탐색에만 사용한다. 출판된 교재는 인용할 부분의 원문을 확인한 경우 배경 근거로 사용할 수 있다.
- 원고 본문에는 저장소, 통합 문헌 목록, 제안서, 로컬 파일, 저장된 조회 기록, 내부 ID(Rxx), 교수 추천, "현재까지" 같은 작업 진행 상태 등 내부 작업용 표현을 쓰지 않는다. 출판 논문의 독자가 확인할 수 있는 방법과 결과만 쓴다. 미실행 단계는 계획 시제로 쓰고, 미완료 상태와 남은 기록은 [이어쓰기 지시문](docs/manuscript/handoff.md)에 둔다.
- 검색과 선별에 관한 계획 및 실제 실행 기록을 구별한다. 검색식·날짜·선별 건수·결과는 기록에 근거해 쓴다. 성능과 학습 효과를 해석할 때 연구가 관찰한 대상, 지원 여부, 평가 시점을 살핀다.

## 인용, 그림, GitHub 반영

- 기존 문헌을 다시 인용할 때는 본문 번호를 재사용한다. 새 문헌은 원고 전체에서 처음 등장하는 순서로 번호를 추가한다. Rxx와 저자–연도 ID는 문헌을 식별하는 키다. 제안서 v3의 번호는 과거 대조용이다. 문단과 절의 순서가 바뀌면 본문, 참고문헌, [통합 문헌 목록](docs/manuscript/reference-inventory.md)의 매핑이 모두 맞는지 확인한다.
- 공식 출판이 확인된 문헌은 해당 판본의 서지와 DOI를 쓴다. SIGraDi 프로그램본의 DOI나 최종 논문집 쪽수를 확인하기 전에는 공식 프로그램 원문과 임시 서지를 기록한다. 최종 원고에는 실제로 인용한 문헌만 첫 등장 순서로 한 번씩 수록한다.
- 그림이 내용을 설명하는 데 필요하면 `diagram-design`을 사용한다. 프로젝트에서 승인한 스타일은 흰 배경에 파란색 강조다. [Fig. 1 HTML](docs/manuscript/figures/craft-feedback-framework.html)과 [SVG](docs/manuscript/figures/craft-feedback-framework.svg)를 참고한다. 그림·표는 각각 본문에서 처음 언급되는 순서로 번호를 붙이고 Word 캡션은 [TIIS 양식 기준](docs/manuscript/tiis-template-notes.md)을 적용한다. 검색과 선별 흐름도는 실제 기록에 맞춰 작성한다.
- 작업을 브랜치에 반영할 때 원고, 인용번호 대조표, 새 근거 노트 및 관련 그림을 함께 검증한다. 다음 세션에 영향을 주는 진행 상태는 [이어쓰기 지시문](docs/manuscript/handoff.md)에 갱신한다.
