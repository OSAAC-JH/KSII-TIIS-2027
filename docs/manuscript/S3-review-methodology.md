# 3. Review Methodology

## 3.1 Review Design and Evidence Roles

We conduct a structured narrative review rather than a meta-analysis. The candidate studies identified so far differ in craft, material, system function, and evaluation design, and they share no common outcome measure. We therefore compare studies through the framework in Section 2 and report the synthesis using selected items from the Synthesis Without Meta-analysis (SWiM) guideline of Campbell et al. [11].

Sources enter the review in one of three roles, defined in **Table 1**: core studies, adjacent studies, and conceptual or methodological sources. Only core studies count as evidence about GenAI in physical craft. We assign each source to one role during screening and report the assignment with the study characteristics.

**Table 1.** Roles of sources in the review

| Role | Inclusion condition | Use in the synthesis |
|---|---|---|
| Core study | Applies GenAI to a defined physical craft task and reports an implementation, making activity, or educational evaluation tied to that task | Primary evidence for RQ1–RQ3 |
| Adjacent study | Addresses a related comparison, such as virtual craft practice or non-GenAI process control | Comparison of specific functions or evaluation designs; not counted as evidence about GenAI in physical craft |
| Conceptual or methodological source | Defines a concept or method used in the review, such as the distinction between performance and learning | Definitions, coding rules, and interpretation of measures |

## 3.2 Identification of Sources

The review began with the references in the project proposal and additional candidates recommended by faculty or identified in the SIGraDi 2026 program. The repository contains 30 distinct seed DOIs, each with a saved Crossref lookup. The lookup returned matching records for 29 seeds. For the remaining seed, it returned a 404 response, and a later check against the publisher's record and the local PDF confirmed the title, authors, and DOI. A reference inventory tracks the bibliographic identity, full-text access, and evidence-check status of each candidate. These records cover the identification and acquisition of candidates; we have not yet documented database search dates, executed queries, or record counts.

We plan to search ACM Digital Library, IEEE Xplore, Scopus, and Web of Science and to trace citations from relevant studies and reviews. The planned search combines terms for craft tasks, such as pottery, glassblowing, woodworking, and weaving, with terms for GenAI and for feedback, learning, making, or fabrication. For each database, we will record the execution date, search string, filters, date limit, and number of records returned. We will also record the source of each record identified through citation tracing and any database we could not access.

## 3.3 Screening and Eligibility

We will remove duplicate records, screen titles and abstracts, and assess potentially eligible reports in full text. We will record counts at each stage and the reason for each full-text exclusion. We will list a report whose full text we cannot obtain as awaiting retrieval, not as excluded; two seed reports currently fall in this category. A flow diagram will report the counts once screening is complete.

A core study must meet the condition in Table 1. A physical craft task involves a maker shaping, assembling, or finishing material through skilled action. Digitally controlled fabrication falls within this scope when the maker interprets material behavior and makes decisions that affect the work. Eligible GenAI uses span craft practice and education, including design before fabrication.

We will code a function as in-process feedback only when a report identifies both the information about the current task that informed the guidance and the point during physical work at which the maker received it (Section 2.1). We will code separately guidance delivered after a task and guidance whose information source the report does not identify.

## 3.4 Data Extraction and Coding

We will assign separate identifiers to reports, studies, and systems and record one entry for each reported function within a task and evaluation condition. Reports that describe the same study will share a study identifier. Reports of distinct studies that use the same system will share a system identifier. We will link documented maker decisions to the relevant function and task. Each entry will cite its source version and location in the report, such as a section, page, table, or figure.

The extraction fields follow the three groups in Fig. 1. For information sources (RQ1), we will record the craft task, materials and tools, the making phase, the setting, and the system's inputs and outputs. We will identify whether the function uses a current measurement, an expert record, a maker's input, a simulation, or a model inference. Where reported, we will record the model and version and how the function uses network services (Section 2.2).

For guidance and judgment (RQ2), we will record who or what provides feedback, its timing and basis, and who decides whether to act on it. We will also record whether the maker accepts, rejects, corrects, preserves, or extends a variation when the study documents that choice.

For evaluation (RQ3), we will record the unit of analysis, sample, comparison condition, metric and denominator, support available during assessment, and the timing and setting of the task. Entries will use *unreported*, *not assessed*, or *not applicable* according to the evidence for each field. The proposal calls for two reviewers to pilot the codebook on six seed cases and reconcile differences before applying it to the full set. We have not yet documented the pilot procedure or its results.

## 3.5 Cross-Study Synthesis

We will organize the synthesis by the three research questions. Following the selected SWiM items [11], we will explain the study groupings and comparison methods, identify which studies contribute to each comparison, and discuss the limitations of the synthesis.

For RQ1, we will compare the sources, timing, and coverage of information a system uses with the states or actions its guidance addresses. For RQ2, we will compare who sets the criteria for correction, who interprets the variation, and who decides how to act. For design and fabrication studies, we will trace validation from generated representations to the procedures and physical outcomes that the study reports. For RQ3, we will compare technical performance, maker experience, and physical task performance alongside any assessments of independent judgment, delayed retention, or transfer. Each comparison will preserve the reported units, denominators, and evaluation conditions and identify where differences in study design limit inference.

## New Reference First Cited in Section 3

[11] M. Campbell, J. E. McKenzie, A. Sowden, S. V. Katikireddi, S. E. Brennan, S. Ellis, J. Hartmann-Boyce, R. Ryan, S. Shepperd, J. Thomas, V. Welch, and H. Thomson, “Synthesis Without Meta-analysis (SWiM) in Systematic Reviews: Reporting Guideline,” *BMJ*, vol. 368, Art. no. l6890, Jan. 2020. [Article (CrossRef Link)](https://doi.org/10.1136/bmj.l6890).
