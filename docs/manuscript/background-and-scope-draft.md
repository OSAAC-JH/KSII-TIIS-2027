# 2. Background and Scope

## 2.1 Physical Craft and Situated Knowledge

In this review, physical craft refers to making in which a person shapes, assembles, or finishes material through skilled action. The term includes hand tools and digitally controlled equipment when the maker interprets material behavior and makes decisions that affect the physical work. An ethnographic study of eight craft traditions described making through both the objects involved, such as tools and materials, and the actions and transformations that unfold over time. The study used techniques including motion capture and audiovisual recording to document selected aspects of those interactions [11]. This distinction is pertinent to AI support because a record of an object's shape describes one aspect of work that also involves movement, tool use, and material change.

We use *tacit craft knowledge* to refer to practical judgment developed through experience and only partly conveyed in explicit instructions. In the ethnographic study, researchers and artisans selected observation points and recording modalities together to capture details relevant to particular gestures [11]. Wheel-throwing participants identified water, hand pressure, and wheel speed as factors that the shape-based feedback did not adequately reflect [6].

We use *maker intent* to refer to the purpose guiding a decision, including a functional requirement, a target form, or a desired surface effect. In the brass machining case, the maker adjusted subsequent cuts to retain and modulate tool marks as part of the intended surface pattern [9]. The interpretation of a visible variation therefore depends on both the material behavior a maker observes and the effect the maker seeks to achieve.

## 2.2 Roles of Generative AI in Craft Workflows

The review distinguishes GenAI functions by their role and timing in a craft task. During design, a system may generate images or models that a maker examines and adapts before fabrication. In ClayScape, Liu et al. combined generated ceramic designs with geometry preparation, clay printing, and glazing. In their fabrication trials, steep overhangs and thin structures could collapse during printing [12]. Generation can also support the development of a fabrication tool. In the brass machining case, AI assisted with writing the wave-generation code, while the maker evaluated the resulting patterns and selected the machining settings [9].

When the aim is guidance, the role of the model depends on its inputs. The wheel-throwing system used computer vision to compare the current clay outline with a target and passed the comparison to a language model to generate suggestions during practice [6]. The glassblowing system used a learner's question to retrieve annotated expert video segments and generate a response linked to the source material [7]. These examples show how the evidence behind guidance can come from the work in progress or from previously documented practice. We use *in-process feedback* for guidance informed by the current task and delivered during physical making, when the maker can use it to decide what to do next.

Computer vision, extended reality, and automatic control can accompany GenAI or serve other roles in a workflow. In the wheel-throwing system, computer vision assessed shape and the mixed-reality interface presented feedback [6]. In a clay printing comparison, Hou et al. used an image classifier to detect visible tearing, then applied predefined rules based on wind speed to adjust printer parameters [13]. In that case, classification and control served a specified production criterion. Comparing these implementations helps identify who sets the criterion, which component applies it, and who can act on the result.

## 2.3 Internet Connectivity and Evidence Sources

Internet connectivity is a property of a reported workflow. It can provide access to a remote model, support retrieval from a remotely hosted collection, or allow makers and instructors to exchange information during a task. The wheel-throwing system reports calls to the OpenAI application programming interface to generate its text suggestions [6]. The glassblowing system reports a Moodle integration for dialogue and access to instructional content [7]. A learning platform identifies how users access an interface, while the placement of models and data requires separate evidence. We record the role of connectivity at the component level and mark deployment details as unreported when the study does not specify them.

**Fig. 1** presents the framework used to relate information sources to guidance, maker judgment, and evaluation. Direct observation by the maker can inform a decision alongside system advice. An adjustment can change the material state and prompt another observation. For education studies, we examine how researchers measure performance and whether they assess independent judgment, delayed retention, or transfer [10].

![Information from the current task, expert records, and maker input may support system guidance. Makers also observe the work directly. Their decisions can change the work, while evaluation examines assisted performance and independent learning.](figures/craft-feedback-framework.svg)

**Fig. 1.**  Conceptual framework for reviewing AI support in physical craft. The dashed return path indicates that a maker's action can change the state available for subsequent observation. The evaluation panel identifies distinct outcomes to assess.

## 2.4 Scope of the Evidence

The core review considers empirical studies that apply GenAI to a defined craft task and report an implementation, a making activity, or an educational evaluation tied to that task. It covers both practice and education, including craft workflows that use GenAI before material work. For claims about in-process support, the report must identify what information the system used from the current task and when the guidance reached the maker. Section 3 will specify the search, screening, and evidence extraction procedures.

Adjacent studies can inform specific comparisons, including how a process controller interprets visible material states [13] and how a virtual practice environment represents craft procedures. In a preliminary desktop study, Partarakis et al. used semantic graphs and a virtual metal stippling environment. Participants attempted guided and then unguided tasks in the same simulation [14]. We use such cases to delimit the interpretation of evidence about real materials and physical skill. Background studies also clarify how to interpret evaluation measures, including performance during practice and learning assessed through retention or transfer [10].

## New References First Cited in Section 2

Numbers [1]–[10] refer to the entries in the [Introduction references](introduction-draft.md#references-for-this-introduction). The four entries below continue that sequence.

[11] X. Zabulis, N. Partarakis, V. Manikaki, I. Demeridou, A. Dubois, I. Moreno, V. Bartalesi, N. Pratelli, C. Meghini, S. Manitsaris, and G. Senteri, “A Digitally Enhanced Ethnography for Craft Action and Process Understanding,” *Appl. Sci.*, vol. 15, no. 10, Art. no. 5408, May 2025. [Article (CrossRef Link)](https://doi.org/10.3390/app15105408).

[12] S. Liu, H. C. S. Mok, L. Ling, T. Klein, and R. LC, “ClayScape: A GenAI-Supported Workflow for Designing Chinese Style Ceramics with Clay 3D Printing,” in *Proc. ACM Designing Interactive Systems Conference*, Singapore, 2026, pp. 2014–2036. [Article (CrossRef Link)](https://doi.org/10.1145/3800645.3812941).

[13] R. Hou, S. Aşut, and C. Andriotis, “Environmental Adaptability in Construction 3D Printing: A Machine Learning-Based Process Control Framework,” presented at SIGraDi 2026, Santiago, Chile, Nov. 18–20, 2026. [Conference program paper, ID 387](https://submission2026.sigradi.org/openconf/modules/request.php?action=view.php&file=1%2F387.pdf&id=387&module=oc_program). DOI and final proceedings pagination to be verified.

[14] N. Partarakis, P. Koutlemanis, I. Demeridou, D. Zourarakis, A. Makris, A. Roussos, and X. Zabulis, “Externalizing Tacit Craft Knowledge Through Semantic Graphs and Real-Time VR Simulation,” *Electronics*, vol. 15, no. 6, Art. no. 1294, Mar. 2026. [Article (CrossRef Link)](https://doi.org/10.3390/electronics15061294).
