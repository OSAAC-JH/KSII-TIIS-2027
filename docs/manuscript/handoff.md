# KSII-TIIS 2027 원고 이어쓰기 지시문

아래 인용 블록을 새 Codex 세션에 붙여넣어 작업을 이어간다.

> KSII-TIIS-2027 서베이 원고를 이어서 작성해 줘. GitHub는 `OSAAC-JH/KSII-TIIS-2027`의 `claude/vibrant-hawking-l3nb7h` 브랜치를 기준으로 삼아. 원문과 공식 양식은 `D:\OneDrive\ASAAC\출판-202701-TIIS Survey Paper`의 `references`와 `TIIS official`에 있어. 교수 검토 제안서 `TIIS_Craft_GenAI_Proposal_Draft_v3.docx`는 OneDrive 폴더 최상위에 있어.
>
> 먼저 저장소 `README.md`, `docs/manuscript/handoff.md`, `docs/manuscript/submission-outline.md`, `docs/manuscript/introduction-draft.md`, `docs/manuscript/background-and-scope-draft.md`, `docs/manuscript/reference-inventory.md`, `docs/manuscript/tiis-template-notes.md` 및 `.agents/skills/literature-evidence/SKILL.md`를 읽어. 현재 작성 지시가 따로 없으면 Section 3 (Review Methodology)에서 실제로 확인 가능한 검색·선별 기록부터 정리하고, 그 기록에 맞춰 초안을 이어가. 연구 절차의 계획과 실행 상태를 구별하고 검색일·검색식·포함/제외 건수·평가 결과를 만들어내지 마.
>
> 문체는 JooHyun Lee와 Junheon Lee의 선행 TIIS 논문(`https://itiis.org/digital-library/106298`, DOI `10.3837/tiis.2026.04.027`)을 참고해. 공식 Word 양식의 절 구성과 참고문헌 표기를 우선 적용해. 영어 논문 문장과 서베이 구성에는 설치된 `sciwrite-prose`, `sciwrite-proposals`의 리뷰 지침, 필요에 따라 `sciwrite-process`를 사용해. [scientific-writing-skills](https://github.com/dvdsosa/scientific-writing-skills)의 다른 스킬은 맡은 작업에 맞춰 사용해.
>
> 인용하려는 주장은 해당 문헌의 원문 본문과 표·그림을 직접 확인하고, `literature-evidence`에 따라 원문 버전·페이지·절·인용 근거와 한계를 기존 문헌별 노트에 남겨. 교수 강의자료는 기술 흐름과 원출처를 찾는 데만 사용해. 학회 프로그램에만 있는 SIGraDi 문헌은 프로그램 원문 링크와 임시 서지를 쓰고, 확인 전에는 DOI와 최종 논문집 쪽수를 기재하지 마.
>
> 기존 인용 [1]–[14]는 같은 번호로 재인용하고, Section 3에서 처음 인용하는 문헌은 등장 순서대로 [15]부터 배정해. 기존 문헌의 중복 참고문헌 항목을 만들지 마. Rxx와 저자–연도 식별자를 문헌 목록에서 유지하고, 새 번호와 해당 원문 근거를 연결해. 원고 순서를 재구성할 때는 모든 절과 References의 첫 등장 순서를 함께 다시 검사해. 변경은 지정 GitHub 브랜치에 반영해.
>
> 필요한 그림에는 `diagram-design`을 사용해. 이 프로젝트의 승인된 스타일은 TIIS 공식 양식을 따른 흰 배경과 파란색 강조다. Fig. 1의 편집용 HTML과 삽입용 SVG는 `docs/manuscript/figures/`에 있어. 실제 선별 기록이 있을 때만 검색 흐름도를 작성하고, 그림 번호와 캡션은 본문 첫 등장 순서로 관리해. OneDrive 문헌 파일은 원문 근거를 확인하는 데 사용해.

## 현재 원고 상태

- 잠정 제목은 *Internet-Connected Generative AI for Human Making in Craft: A Critical Review of In-Process Feedback and Learning*이다. 세 연구 질문은 관찰·표현, 피드백·제작자 판단, 수행·학습이다.
- Introduction에 [1]–[10], Background and Scope에 새 [11]–[14]를 배정했다. 문헌별 원문 근거와 서지는 [통합 문헌 목록](reference-inventory.md)에서 찾는다.
- Section 2의 [Fig. 1 HTML](figures/craft-feedback-framework.html)과 [삽입용 SVG](figures/craft-feedback-framework.svg)는 사례를 분석하는 개념 틀이다. Fig. 1은 연구 결과, 시스템 평가, 검색·선별 건수를 표시하지 않는다.
- 초기 OneDrive 대조에서 원문을 확보하지 못한 R14 (woodworking flipped classroom)와 R23 (sewing sequence planning)은 확보 여부부터 다시 확인한다. SIGraDi 2026의 Min과 Hou는 학회 프로그램 원문을 근거로 사용했고 최종 DOI와 논문집 쪽수 확인이 남아 있다.
- `references`에 둔 두 교수 교재는 출판된 자료다. 사용하려는 주장의 구체적인 원문 페이지를 확인했을 때 배경으로 인용할 수 있다. 초록과 결론은 실제 문헌 종합 결과에 맞춰 후속 작성한다.
