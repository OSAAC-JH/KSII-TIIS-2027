# 4. Observation and Representation (RQ1)

Systems can work with a measurement of the object, an expert record, or an input supplied by the maker. Each source describes a different part of the task. Using the fields in Table 2, this section compares the information available to each function, what the function derives from it, and when that information is available. The section draws on six studies from the initial set (Section 3.2) whose full texts describe the information source of at least one function. Three are core studies [6]–[8]. Three are adjacent studies from architectural fabrication, non-GenAI process control, and virtual practice [12]–[14].

## 4.1 Current-Task Measurement

The wheel-throwing system used a webcam to capture the clay outline during shaping and identified features such as the neck, body, and base. Its software compared the current outline with a stored target and used the comparison to support a mixed-reality overlay and text suggestions [6]. The system could therefore address visible differences in form as they developed.

Current measurements can also support a later stage of fabrication. Reyes et al. provide an adjacent case from architectural fabrication, in which a language model assisted tool development rather than the making task itself. In their robotic timber pavilion, the design team rescanned each timber bifurcation in its fixture before machining. The team used the updated scan to compare available timber with the reconstructed column geometry and adjust the machinable form before preparing tool paths [12]. The scan described the current stock and its position at a particular stage. The wheel-throwing camera, by comparison, captured changes during manual shaping [6].

Hou et al. provide an adjacent example of non-GenAI process control. In laboratory clay printing, a classifier examined camera images of the latest visible layer for surface tearing. Once it flagged a defect, the controller read wind speed from an anemometer display and used predefined thresholds to adjust printing parameters [13]. Surface tearing and wind speed entered the workflow at different points and supported different decisions.

## 4.2 Expert Records and Maker Input

In the glassblowing system, an apprentice's question drives a search of annotated expert video and teaching material. The system refines the query using language from the retrieved records, searches again, and returns an explanation with relevant video segments [7]. The question supplies the topic and any details the apprentice states. The video supplies an example of prior expert practice. **Fig. 2** compares this path with shape-based guidance during wheel-throwing [6], including when each source is captured and which step uses a remote service.

![Two information paths. A live clay outline captured during shaping supports shape comparison and guidance through a remote text-generation service in wheel-throwing. An apprentice's question and expert records from earlier sessions support retrieval with remote embeddings and a source-linked answer in glassblowing.](figures/rq1-information-paths.svg)

**Fig. 2.** Information paths, timing, and remote services for shape-based guidance in wheel-throwing [6] and retrieval-based guidance in glassblowing [7].

Maker input can also convey a design constraint. In a practice-based ceramic study, the researcher, a product designer with limited ceramic-making experience, generated design concepts and produced the pieces by hand with a ceramic instructor. The instructor attended every studio session in an advisory role, guiding technique and troubleshooting faults, while the researcher made the design decisions and selected the generated concepts [8]. For a wall panel, the researcher revised text prompts to specify visual preferences and tile dimensions and uploaded a reference image. These inputs expressed the researcher's intent and gave the model material for generating alternatives before fabrication.

## 4.3 Derived Representations

The wheel-throwing workflow translates a camera observation into a geometric comparison and uses the comparison to generate guidance [6]. In the timber workflow, the scan represents the available stock, the reconstructed geometry represents the intended machinable body, and the language model helps the team write and adapt scripts. Designers set the objectives, adjusted parameters, and evaluated the geometry [12]. The role of the language model in that case was tool development.

A generated image offers another kind of representation. In the ceramic study, generated designs offered alternatives that the researcher selected and, with the instructor's guidance, adapted for physical production [8]. In an adjacent virtual stippling case, Partarakis et al. mapped interface input to parameters such as positioning, angle, and impact force. The simulator used those parameters to render surface deformation. The user study ran in desktop mode with mouse and keyboard input [14]. The displayed deformation represented the simulator's response to an action in a virtual task.

## 4.4 Network Functions and Processing Location

In wheel-throwing, the OpenAI API generates text suggestions from shape-based evaluation, and servers relay results to the mixed-reality system [6]. In glassblowing, the Infomaniak AI API supplies document embeddings for retrieval, while a Moodle plugin presents the dialogue and retrieved sources. The hosting location of the record collection and the service used for final response generation are unreported in the description of the current pipeline [7]. Neither report provides a measured response delay or describes behavior during loss of connectivity [6], [7]. The ceramic study reports the service and its period of use, DALL·E 3 through the ChatGPT Plus interface between March and October 2024. Because the consumer interface did not expose model snapshots, the study could report the period but not a fixed model version [8].

The clay printer illustrates why an API alone leaves the deployment question open. The paper describes an image server on a Raspberry Pi, classifier execution on a laptop, and parameter overrides sent through the OctoPrint API. Internet connectivity for these links is unreported [13]. **Table 3** brings together the information source, the derived representation, and the reported computing arrangement for each case.

**Table 3.** Information sources, representations, and reported network roles in six cases

| Study and task | Source and timing | Representation or output | Connected function, processing location, and model |
|---|---|---|---|
| Wheel-throwing [6] | Webcam outline during physical shaping | Comparison with target form, shape overlay, text suggestions | Remote model inference for text suggestions through a third-party service (OpenAI API; "GPT4" in the system diagram). Servers relay results to the mixed-reality interface; their operator and the study date are unreported. |
| Glassblowing instruction [7] | Apprentice's question during study and annotated expert recordings from earlier sessions | Refined query, retrieved evidence, and answer linked to a video segment | Remote model inference for document embeddings through a third-party service (Infomaniak AI API). Dialogue through a local Moodle plugin. Record hosting, the final answer service, and the study date are unreported. |
| Ceramic design [8] | Researcher's text prompts and reference image before physical production | Generated design alternatives for the researcher's selection and adaptation | Remote model inference for image generation through a third-party service (DALL·E 3 with GPT-4 in the ChatGPT Plus interface), March–October 2024. |
| Robotic timber fabrication, adjacent (architectural fabrication) [12] | Scan and fixture rescan of timber before machining | Registered scan and adjusted fabrication geometry. Language model assists script development. | Third-party model (OpenAI GPT-5.2) for tool development; access mode and study date unreported. Network dependence of scanning and machining unreported. |
| Clay printing, adjacent (non-GenAI process control) [13] | Images of the visible layer during printing. Wind-speed reading after a defect flag. | Surface-tearing classification and rule-based parameter changes | Processing on local equipment: Raspberry Pi image server and laptop classifier, with parameter overrides through the OctoPrint API. Internet connectivity unreported. |
| Metal stippling, adjacent (virtual practice) [14] | Mouse and keyboard actions during a desktop simulation | Simulated tool action and rendered surface deformation | Network role in the desktop task unreported. |

## 4.5 What Remains Unobserved

A source can support one kind of guidance while leaving relevant material conditions unresolved. Wheel-throwing participants reported that shape-based guidance gave them little information about water use, hand pressure, and wheel speed. Some looked for those cues in expert demonstrations [6]. In clay printing, Hou et al. likewise note that visible surface images cannot establish interlayer bonding or internal mechanical properties [13]. Expert examples can show how an action is usually performed, and maker descriptions can make a goal explicit. The cases show why each claim about guidance needs to specify the state or action represented, when it was represented, and how the information was obtained. Section 5 uses that distinction to examine the grounds for guidance and the maker's decisions.

## New References First Cited in Section 4

[12] M. Reyes, M. Arnett, Á. Arroyo, Y. Mosqueira, and C. Torres, “Negotiating Complexity: Hybrid Computational Mediation for Non-Standard Timber Robotic Fabrication,” presented at SIGraDi 2026, Santiago, Chile, Nov. 18–20, 2026. [Conference program paper, ID 643](https://submission2026.sigradi.org/openconf/modules/request.php?action=view.php&file=1%2F643.pdf&id=643&module=oc_program).

[13] R. Hou, S. Aşut, and C. Andriotis, “Environmental Adaptability in Construction 3D Printing: A Machine Learning-Based Process Control Framework,” presented at SIGraDi 2026, Santiago, Chile, Nov. 18–20, 2026. [Conference program paper, ID 387](https://submission2026.sigradi.org/openconf/modules/request.php?action=view.php&file=1%2F387.pdf&id=387&module=oc_program).

[14] N. Partarakis, P. Koutlemanis, I. Demeridou, D. Zourarakis, A. Makris, A. Roussos, and X. Zabulis, “Externalizing Tacit Craft Knowledge Through Semantic Graphs and Real-Time VR Simulation,” *Electronics*, vol. 15, no. 6, Art. no. 1294, Mar. 2026. [Article (CrossRef Link)](https://doi.org/10.3390/electronics15061294).
