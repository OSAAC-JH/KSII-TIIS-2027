# 2. Analytical Framework

A potter can state a target profile, feel the wall yield, and adjust hand pressure as the clay turns. Knowing when to ease off draws on earlier attempts. Deciding whether a variation is worth keeping also draws on aesthetic and cultural judgment. As sensing and robotic control improve, systems may model or reproduce more aspects of tacit and embodied skill, including how a practiced movement responds to the material.

Material feedback is information about how a workpiece responds to an action, such as a change in shape or resistance. Makers may sense that response directly or inspect a measurement. We use in-process feedback for guidance based on the current task that reaches the maker in time to inform the next action during physical work. The wheel-throwing overlay indicated where to push or pull during shaping, while a summary of the final vessel informed a later attempt [\[6\]](references.md#ref-6).

[Fig. 1](#fig-1) follows information from its source through interpretation, action, and evaluation. A sensor measures some property of the current work. An expert record preserves an earlier action. A maker can state an intention or constraint that neither source reveals. A model may infer a stitch connection, generate an image, or select a tool action from those inputs. We distinguish the property supplied to the model from the property it derives. The maker can also inspect the material directly and use that observation to accept, change, or set aside a suggestion.

<a name="fig-1"></a>

![Information from the current task, expert records, and maker input may support system guidance. Makers also observe the work directly. Their decisions can change the work, while evaluation examines assisted performance and independent learning.](figures/craft-feedback-framework.svg)

**Fig. 1.**  Conceptual framework for reviewing AI support in physical craft.

Within one craft task, a retrieval-augmented language model can supply a documented procedure, a multimodal model can interpret sensor readings, an AI agent can revise a proposed action, and a robot can move a tool on the workpiece. We identify connectivity at the step that uses it, such as retrieval, remote inference, or communication with an instructor. For RQ1, we ask which cues a system can capture or infer [\[6\]](references.md#ref-6). For RQ2, we ask which choices it supports or automates and where the maker can intervene [\[8\]](references.md#ref-8). For RQ3, we ask what makers can do with guidance and what they can recognize, judge, or do independently on a later piece [\[12\]](references.md#ref-12). These questions distinguish the expansion of AI capabilities from the development of human craft expertise.

Sennett links skilled habits to handwork and reflection [\[13\]](references.md#ref-13). Polanyi’s probe conveys touch through pressure on the hand [\[14\]](references.md#ref-14). In Pye’s workmanship of risk, quality depends on judgment and dexterity during making [\[15\]](references.md#ref-15). For Schön, reflection-in-action begins when a surprise prompts the practitioner to experiment [\[16\]](references.md#ref-16). Ingold shows how the resistance of willow helps shape a basket [\[17\]](references.md#ref-17). In Section 5.2, marks on brass guide the next cut, and a basket takes shape during weaving. [Table 1](#table-1) links five overlapping aspects of craft knowledge to system support, maker judgment, and proposed tests of independent performance.

<a name="table-1"></a>

**Table 1.**  Forms of craft knowledge, system support, and maker judgment in the reviewed cases

| **Craft knowledge** | **Decision in making** | **Reported system support** | **Maker judgment and proposed tests** |
| --- | --- | --- | --- |
| Explicit knowledge | In what order should garment pieces be assembled? | A sewing planner used pattern data and production rules to propose an assembly order [\[18\]](references.md#ref-18). | Experts answered design-specific questions flagged during verification. Can a learner plan and explain the order for a new pattern? |
| Sensory knowledge | Does a change in the clay wall call for less pressure? | A camera tracked the vessel profile. An overlay showed where it departed from the target [\[6\]](references.md#ref-6). | The potter can feel how the wall yields. Can a learner detect and respond to a change on a new piece by sight and touch? |
| Tacit knowledge | When does a practiced gesture suit the piece at hand? | A glassblowing system retrieved a recording of an expert’s gesture [\[7\]](references.md#ref-7). A metal stippling simulator encoded tool angle and impact force [\[19\]](references.md#ref-19). | The glassworker judges when to act on hot glass. Can an apprentice choose that moment on a different piece? |
| Embodied knowledge | How should a grasp change the shape of the clay? | SculptDiff learned from human demonstrations to select and execute grasps toward a target shape [\[20\]](references.md#ref-20). | The study assessed the robot. Can a learner shape a new piece independently after assisted practice? |
| Aesthetic and cultural judgment | Which elements of a proposed motif belong in the embroidery? | Generated animal motifs gave Huayao embroiderers alternatives to consider [\[10\]](references.md#ref-10). | Makers rejected unfamiliar animals and revised outlines in cloth. Can an apprentice select and adapt a motif using local criteria? |
