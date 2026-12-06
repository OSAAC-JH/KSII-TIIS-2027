# 3. Review Methodology

## 3.1 Review Design and Evidence Roles

We conduct a structured narrative review rather than a meta-analysis. The candidate studies differ in craft, material, system function, and evaluation design, and they share no common outcome measure. We therefore compare studies through the framework in Section 2 and report the synthesis using selected items from the Synthesis Without Meta-analysis (SWiM) guideline of Campbell et al. [11].

Sources enter the review in one of three roles, defined in **Table 1**: core studies, adjacent studies, and conceptual or methodological sources. Only core studies count as evidence about GenAI in physical craft. We assign each source to one role during screening and report the assignment with the study characteristics.

**Table 1.** Roles of sources in the review

| Role | Inclusion condition | Use in the synthesis |
|---|---|---|
| Core study | Applies GenAI to a defined physical craft task and reports an implementation, making activity, or educational evaluation tied to that task | Primary evidence for RQ1–RQ3 |
| Adjacent study | Addresses a related comparison, such as virtual craft practice or non-GenAI process control | Comparison of specific functions or evaluation designs; not counted as evidence about GenAI in physical craft |
| Conceptual or methodological source | Defines a concept or method used in the review, such as the distinction between performance and learning | Definitions, coding rules, and interpretation of measures |

## 3.2 Identification of Sources

The review started from a seed set of 30 publications identified while planning the review, supplemented by studies recommended by domain experts and papers presented at SIGraDi 2026. We checked the bibliographic record of each seed against Crossref and, where Crossref returned no match, against the publisher's record and the full text. For every candidate, we track bibliographic identity, full-text access, and whether each cited claim has been checked against the source.

We plan to search ACM Digital Library, IEEE Xplore, Scopus, and Web of Science and to trace citations from relevant studies and reviews. The planned search combines craft terms (e.g., ceramic\*, pottery, glassblow\*, woodwork\*, weav\*, knit\*, crochet, filigree, and sew\*) with GenAI terms (e.g., "generative AI," "large language model\*," "vision-language model\*," and "text-to-image") and with terms for feedback, learning, making, or fabrication. For each database, we will record the execution date, search string, filters, date limit, and number of records returned. We will also record the source of each record identified through citation tracing and any database we could not access.

## 3.3 Screening and Eligibility

We will remove duplicate records using a recorded matching rule, screen titles and abstracts, and assess potentially eligible reports in full text. We will record counts at each stage and the reason for each full-text exclusion. We will list a report whose full text we cannot obtain as awaiting retrieval, not as excluded. A flow diagram will report the counts once screening is complete.

A core study must meet the condition in Table 1. A physical craft task involves a maker shaping, assembling, or finishing material through skilled action. Digitally controlled fabrication falls within this scope when the maker interprets material behavior and makes decisions that affect the work. Eligible GenAI uses span craft practice and education, including design before fabrication. Internet connectivity is not an eligibility condition; we will code it for every included function (Section 3.4).

We will code a function as in-process feedback only when a report identifies both the information about the current task that informed the guidance and the point during physical work at which the maker received it (Section 2.1). We will code separately guidance delivered after a task and guidance whose information source the report does not identify.

## 3.4 Data Extraction and Coding

We will assign separate identifiers to reports, studies, and systems and record one entry for each reported function within a task and evaluation condition. Reports that describe the same study will share a study identifier. Reports of distinct studies that use the same system will share a system identifier. We will link documented maker decisions to the relevant function and task. Each entry will cite its source version and location in the report, such as a section, page, table, or figure.

The extraction fields follow the framework in Fig. 1; **Table 2** lists them. For information sources (RQ1), we will code each input by source: a current measurement, an expert record, or a maker's input. For a current measurement, we will also record the capture device, such as an external camera or a wearable sensor, and the state or action it represents. We will code separately the representations a system derives from these inputs, such as simulations, model inferences, and generated designs, which correspond to the "Interpret inputs" step in Fig. 1. This distinction separates what a system observes from what it infers.

We will code connectivity for each component of a function rather than for the system as a whole, because one system can combine remote and local processing (Section 2.2). For each connection, we will code which of the functions defined in Section 2.2 it supports: remote model inference, retrieval from a remote repository, or exchange of information between makers and instructors or among makers. We will also record where each component runs: on the maker's device, on a server operated by the research team or institution, or through a third-party service. We will record the study date with the model and version, because a remotely accessed model can change between studies. Where a learning platform appears, we will record whether it hosts content, supports exchange between people, or executes the guidance function. We will record response delay and the system's behavior when a connection fails only when a report states them.

For guidance and judgment (RQ2), we will first code the provider of each piece of guidance: the system, an instructor or expert, another maker, or a combination. When a person and a system both contribute, we will record which provider produced which part of the guidance and whether a person reviewed or reframed the system's output before the maker received it. This distinction serves RQ2: an instructor who reviews system output can apply a criterion that the system does not. We will also record the target, trigger, timing, and delivery interface of each piece of guidance and the information source the report links it to.

We will code judgment apart from provision by recording who proposed a change, who set the criterion, which component applied it, and who decided how to act (Section 2.3). We will code the criterion as a target geometry, a functional requirement, or an intent the maker expressed. We will record whether the maker accepts, rejects, corrects, preserves, or extends a variation only when the study documents that choice. For a generated design, we will code how the study validates it: by visual inspection, expert judgment of feasibility, an executable procedure, or a completed physical artifact.

For evaluation (RQ3), we will record the fields in Table 2 and classify each assessment of makers as assisted performance, independent judgment, retention, or transfer, following Fig. 1. Technical evaluations that involve no maker form a separate category.

Entries will use *unreported*, *not assessed*, or *not applicable* according to the evidence for each field. We will code a processing location, a guidance provider, or a maker decision only when a report states it. Two reviewers will pilot the codebook on six seed studies that together cover live sensing, retrieval of expert records, simulation, and instructor-mediated feedback, and will reconcile differences before applying it to the full set.

**Table 2.** Extraction fields by group in the framework

| Field group | Fields | Research question |
|---|---|---|
| Context | Report, study, system, and function identifiers; craft task; materials and tools; making phase; setting; source location in the report | All |
| Information sources | Input source (current measurement, expert record, or maker input); capture device; state or action represented; derived representation (simulation, model inference, or generated design) | RQ1 |
| Connectivity | Function (remote model inference, remote retrieval, or exchange between people); service or platform; model, version, and study date; data sent and returned; processing location; platform role; response delay and behavior on connection failure | RQ1, RQ2 |
| Guidance | Provider (system, instructor or expert, another maker, or a combination); review or reframing of system output by a person; target; content; trigger; timing relative to physical work; modality and delivery interface; linked information source; uncertainty stated | RQ2 |
| Maker judgment | Proposer; criterion and who set it; component that applied it; decision maker; documented response to the variation; validation of generated designs | RQ2 |
| Evaluation | Claimed outcome; unit of analysis; sample; comparison condition; metric and denominator; assessor (automatic metric, expert rating, or self-report); support during assessment; timing and setting; outcome type | RQ3 |

## 3.5 Cross-Study Synthesis

We will organize the synthesis by the three research questions. Following the selected SWiM items [11], we will explain the study groupings and comparison methods, identify which studies contribute to each comparison, and discuss the limitations of the synthesis. Adjacent studies will appear only in comparisons labeled as such and will not support conclusions about GenAI in physical craft.

For RQ1, we will cross-tabulate the information a system uses (its sources, timing, and coverage) and the representations it derives from that information against the provider, timing, and target of its guidance. For each function, we will note whether the report links the guidance to its source, whether the source captures the state the guidance addresses, and whether the evaluation tests the guidance against that state. We will compare connected components by function and processing location and identify which guidance depends on a remote service.

For RQ2, we will compare direct system guidance with guidance that an instructor mediates, and compare who sets the criteria for correction, who interprets the variation, and who decides how to act. In design and fabrication studies, RQ2 also covers how each study validates a generated representation through fabrication procedures and physical outcomes.

For RQ3, we will compare technical performance, maker experience, the quality of finished work, and physical task performance alongside any assessments of independent judgment, delayed retention, or transfer. Each comparison will preserve the reported units, denominators, and evaluation conditions and identify where differences in study design limit inference.

## New Reference First Cited in Section 3

[11] M. Campbell, J. E. McKenzie, A. Sowden, S. V. Katikireddi, S. E. Brennan, S. Ellis, J. Hartmann-Boyce, R. Ryan, S. Shepperd, J. Thomas, V. Welch, and H. Thomson, “Synthesis Without Meta-analysis (SWiM) in Systematic Reviews: Reporting Guideline,” *BMJ*, vol. 368, Art. no. l6890, Jan. 2020. [Article (CrossRef Link)](https://doi.org/10.1136/bmj.l6890).
