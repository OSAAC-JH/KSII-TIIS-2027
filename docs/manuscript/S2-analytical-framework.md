# 2. Analytical Framework

## 2.1 Theoretical Foundations of Craft Expertise

Sennett traces skilled habits to handwork and reflection [\[13\]](references.md#ref-13). For Polanyi, learners must interpret what a demonstration shows [\[14\]](references.md#ref-14). A potter can demonstrate a gesture, but an apprentice must learn to feel when the clay yields.

Tools can shift when this judgment is exercised. In Pye’s account of printing, skill goes into preparing the type before the press runs. In the workmanship of risk, quality depends on decisions made as work proceeds [\[15\]](references.md#ref-15). For Schön, an unexpected result can prompt the maker to try a different move and reconsider the understanding that guided the first one [\[16\]](references.md#ref-16).

In Ingold’s weaving exercise, the willow branches that resisted bending also held the basket together [\[17\]](references.md#ref-17). Working against that resistance taught the weavers something about the form they could make. We therefore ask both how AI can represent or perform skilled actions and what opportunities makers have to develop their own judgment through material exploration.

## 2.2 Analytical Framework for AI-Assisted Craft

Material feedback is information about how a workpiece responds to an action. In-process feedback draws on the current task and reaches the maker in time to guide the next action. In wheel throwing, an overlay indicated where to push or pull during shaping. A summary of the finished vessel informed a later attempt [\[6\]](references.md#ref-6).

[Fig. 1](#fig-1) traces information from its source to a decision. A sensor measures the current work, an expert record preserves an earlier action, and the maker can supply an intention. A model can use these inputs to infer a stitch connection or select a tool action. Makers can inspect the material directly and decide whether to follow a suggestion.

<a name="fig-1"></a>

![Information from the current task, expert records, and maker input may support system guidance. Makers also observe the work directly. Their decisions can change the work, while evaluation examines assisted performance and independent learning.](figures/craft-feedback-framework.svg)

**Fig. 1.**  Conceptual framework for reviewing AI support in physical craft.

For RQ1, we identify which cues a system captures or infers [\[6\]](references.md#ref-6) and where connectivity supports retrieval, remote inference, or communication with an instructor. For RQ2, we ask who chooses or carries out an action and when the maker can intervene [\[8\]](references.md#ref-8). For RQ3, we examine what makers do with guidance and what they can judge or do independently on a later piece [\[12\]](references.md#ref-12).

[Table 1](#table-1) links five overlapping aspects of craft knowledge to system support and maker judgment. Its last column proposes tests of independent performance, such as asking a potter to shape a new piece without the overlay. [Table 5](S6-performance-and-learning.md#table-5) reports what researchers actually assessed, including how potters shaped clay with guidance and what they reported afterward.

<a name="table-1"></a>

**Table 1.**  Forms of craft knowledge, system support, and maker judgment in the reviewed cases

| **Craft knowledge** | **Decision in making** | **Reported system support** | **Maker judgment and proposed tests** |
| --- | --- | --- | --- |
| Explicit knowledge | In what order should garment pieces be assembled? | A sewing planner used pattern data and production rules to propose an assembly order [\[18\]](references.md#ref-18). | Experts answered design-specific questions flagged during verification. Can a learner plan and explain the order for a new pattern? |
| Sensory knowledge | Does a change in the clay wall call for less pressure? | A camera tracked the vessel profile. An overlay showed where it departed from the target [\[6\]](references.md#ref-6). | The potter can feel how the wall yields. Can a learner detect and respond to a change on a new piece by sight and touch? |
| Tacit knowledge | When does a practiced gesture suit the piece at hand? | A glassblowing system retrieved a recording of an expert’s gesture [\[7\]](references.md#ref-7). A metal stippling simulator encoded tool angle and impact force [\[19\]](references.md#ref-19). | The glassworker judges when to act on hot glass. Can an apprentice choose that moment on a different piece? |
| Embodied knowledge | How should a grasp change the shape of the clay? | SculptDiff learned from human demonstrations to select and execute grasps toward a target shape [\[20\]](references.md#ref-20). | The study assessed the robot. Can a learner shape a new piece independently after assisted practice? |
| Aesthetic and cultural judgment | Which elements of a proposed motif belong in the embroidery? | Generated animal motifs gave Huayao embroiderers alternatives to consider [\[10\]](references.md#ref-10). | Makers rejected unfamiliar animals and revised outlines in cloth. Can an apprentice select and adapt a motif using local criteria? |
