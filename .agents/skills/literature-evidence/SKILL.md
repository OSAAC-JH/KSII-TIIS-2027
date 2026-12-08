---
name: literature-evidence
description: Read papers in the repository references folder and prepare consistent, source-anchored Markdown literature notes for the TIIS craft and generative AI survey. Use when cataloguing, summarizing, extracting citation evidence, updating literature notes, or preparing source-grounded manuscript claims.
---

# Literature evidence notes

Create one accurate, searchable evidence note per work. The project studies internet-connected generative AI for human making in craft. Its research questions are in the repository README: RQ1 observation and representation, RQ2 feedback and maker judgment, and RQ3 performance and learning. A paper may relate to none, one, or several; do not force a fit.

## Inputs and storage

- Work from the repository root and read the project [AGENTS.md](../../../AGENTS.md) for the OneDrive workspace location. Check the user's OneDrive `references/` for source files, with the materials in the repository's `references/` as a secondary location. Inspect files without changing, renaming, or deleting them unless the user asks. Read PDF, Markdown, text, HTML and DOCX where available. If a supplied ZIP contains a LaTeX manuscript, inspect its source and record which version the evidence comes from.
- Save notes separately under `docs/literature/notes/`. Maintain `docs/manuscript/reference-inventory.md` as the sole canonical literature register; link each note from its existing entry and do not create a second bibliography or index. Create directories only when processing documents. Use UTF-8. Keep user notes and edits; inspect an existing note and merge carefully, retaining manual annotations and unresolved questions. Do not overwrite or duplicate it blindly.
- Name each cited note with its current manuscript citation number (two digits) and a short title, for example `06 Reshaping Craft Learning.md`; use `Uncited` plus a short title for works not cited in the current manuscript. When citation order changes, update filenames, links, and the reference inventory together. Retain R01–R30 and author–year identifiers as internal identity keys in note contents and the inventory. Cross-check a verified seed DOI against the title and authors in the source and `data/crossref_check.json`; metadata alone does not establish full-text content. Never assign an R number by filename, guessed title, or order. If identity or versions conflict, record the mismatch and do not merge until resolved. Record the DOI when known.
- When different versions exist, identify which file and version each note analyzes. Keep separate evidence where versions differ. Do not treat a preprint as the published text without verification.

## Workflow

1. Inventory the requested files and existing notes. If the request says all, process available readable files, report counts and every blocked or skipped item; do not silently omit any. Match by DOI and source metadata. Do not download extra files unless the user requests it.
2. Read the actual source, not only metadata or abstract. For text PDFs, use `pdftotext -layout` into a temporary location and check that extracted text is meaningful and matches the source. Preserve form-feed page boundaries; extraction page number is a PDF page index, not necessarily the printed page. Inspect relevant original pages for columns, tables, figures, formulas, and quotes where extraction may be wrong. If scanned or extraction is unreliable, use available visual/OCR tools where possible; otherwise mark the limitation and leave unsupported claims unverified.
3. Capture research design and findings with sample, context, measured outcomes, and the authors' stated limitations as applicable. Separate the paper's results, the authors' interpretation, and our own synthesis. Differentiate proposed systems from evaluated systems, performance during assistance from independent learning, and association from causation. Record negative and conflicting evidence. For review, theory, or position papers, adapt the fields and identify source type rather than inventing a study or sample.
4. Prepare citation evidence using the template below. Every substantive evidence item needs a precise source locator and a status. Prefer printed page plus section; when unavailable, use PDF page index with that label, or section and paragraph for unpaginated HTML. For tables or figures include their number. Never guess a page, quote, result, DOI, or method. If only an abstract or excerpt is available, say so and limit claims to what it supports.
5. Update the canonical literature register with identity, note and source links, reading status, evidence status, and RQ tags. Use repository-relative Markdown links with spaces URL-encoded where needed. Avoid listing raw document text in the register. Flag metadata-only, inaccessible, scanned, and unresolved works explicitly.
6. When drafting, use notes for discovery and synthesis, then reopen the original source at the recorded location before using a factual claim or quotation. Confirm the claim's scope, qualification, and citation against the source version. A note or DOI verification alone is not proof of claim support. Mark unsupported or unverified assertions for follow-up rather than presenting them as established.

## Standard note template

Use Korean for explanatory notes by default, retaining original titles and terminology. Use English when requested. Omit no section: use `해당 없음` with a reason or `미확인` instead of inventing an answer.

```markdown
# [ID] 원문 제목

## 식별 및 접근
- 저자 / 연도 / 출판처:
- DOI / URL:
- 원문 파일: [파일명](상대경로)
- 버전: 출판본 / 프리프린트 / 기타 / 미확인
- 확인 범위: 원문 전체 / 일부 / 초록만 / 서지정보만
- 읽기 방법과 제약: 텍스트 추출 / 원문 페이지 직접 확인 / OCR 등, 누락이나 품질 문제
- 확인일: YYYY-MM-DD

## 핵심 요약
- 연구 목적과 질문:
- 문헌 유형, 방법 및 맥락: 대상·표본·재료·시스템·비교 조건 등 해당 사항
- 주요 결과: 수치와 조건을 포함하고 저자의 해석과 구분
- 한계와 적용 범위: 저자 명시 / 분석자 관찰을 각각 표시

## 연구 질문과의 관련성
- RQ1 관찰·표현:
- RQ2 피드백·판단:
- RQ3 수행·학습:
- 직접적 근거와 간접적 관련성 또는 해당 없음을 구분

## 인용 근거
| ID | 활용할 주장 또는 사실 (패러프레이즈) | 근거 위치 | 확인 상태와 범위 | 주의·맥락 |
|---|---|---|---|---|
| E01 | 원문이 실제로 뒷받침하는 내용 | 인쇄 p. / PDF 페이지 / 절 / 표·그림 | 원문 확인 / 초록만 / 미확인 | 조건·제한·상충 내용 |

## 직접 인용 후보
- 필요할 때만 짧은 원문 발췌, 정확한 출처 위치 및 원문 직접 확인 여부를 기록. 번역과 원문을 구분하고 긴 발췌는 피한다. 없으면 `없음`.

## 본문 활용 및 연결
- 가능한 활용 위치와 다른 문헌과 비교할 논점: 잠정적 제안임을 표시
- 다른 문헌과 연결할 때 해당 문헌의 근거도 별도로 확인

## 미확인 사항과 후속 작업
- 접근 불가 페이지, 불일치, 검증할 주장 또는 추가 확인 사항. 없으면 `없음`.
```

An evidence entry marked `원문 확인` means the actual relevant passage was inspected; extraction or an abstract alone must not be represented as full-text verification. For quotes check exact wording against the original. In the register, do not imply that a note is complete if sections could not be checked.
