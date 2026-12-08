# 7. Discussion

## 7.1 Keeping Material and Aesthetic Decisions with the Maker

A potter who sees a wall bow outward can inspect the clay before changing pressure or speed. An interface could show where the profile diverged and let the potter decide whether the shape needs correcting [\[6\]](references.md#ref-6). A retrieved demonstration could likewise identify whose gesture is shown and on which piece it was recorded [\[7\]](references.md#ref-7). In both cases the maker can compare the suggestion with the material while there is still time to act.

The same principle applies to network timing. A maker working hot glass may have no opportunity to use an otherwise relevant answer before the material changes [\[41\]](references.md#ref-41). An evaluation should record when the state was observed, when the answer arrived, and whether the maker could still act. It should identify the remote component, the model or period of use, and the behavior during a lost connection. In a system that can intervene directly, it should also document who can suspend the action or override its criterion [\[9\]](references.md#ref-9), [\[27\]](references.md#ref-27), [\[46\]](references.md#ref-46).

In the Huayao embroidery study, text, reference images, or marked regions gave the system a basis for generating motifs (RQ1). The embroiderers drew on local knowledge to reject unfamiliar animals and on practiced hand movements to alter other outlines as they stitched (RQ2) [\[10\]](references.md#ref-10). Their revisions show what experienced makers could explore with AI. Whether an apprentice could later recognize and adapt a suitable motif independently (RQ3) would require observing the apprentice at work. Zoran describes a shift from practicing technique to prompting and selection [\[57\]](references.md#ref-57), and Dalsgaard argues that finished-looking outputs may favor familiar combinations [\[58\]](references.md#ref-58). Some practitioners reported that a polished reference anchored later choices [\[41\]](references.md#ref-41). A studio could keep discarded alternatives with a material trial and the finished piece. The maker could then show which detail changed, where it changed, and why it mattered.

## 7.2 Giving Learners Practice in Material Judgment

On the wheel, instructors could give one group immediate guidance and ask another group to inspect the clay and explain its choice before receiving the same guidance. With the overlay and suggestions withdrawn, a delayed test on the practiced form could assess retention, and a test on a different form could assess transfer. Both tests could record what learners notice, how they respond, and any help the instructor supplies [\[12\]](references.md#ref-12), [\[55\]](references.md#ref-55). The comparison would test whether interpreting feedback from the material before seeing a suggestion helps learners develop judgment [\[59\]](references.md#ref-59).

## 7.3 Limits of the Evidence

The cases span different materials, actors, and assessment units. A selected garment documents a production route [\[51\]](references.md#ref-51). A fixed-order comparison in which eight artists painted with a human partner and then a robot documents experiences under that sequence [\[46\]](references.md#ref-46). Neither provides an estimate of outcomes across crafts. Our account of the woodworking course draws on its published abstract [\[11\]](references.md#ref-11). Park and Kim compared proposed sewing sequences for 100 garment patterns with expert reference sequences and asked experts to rate the proposed sequences for practicality [\[18\]](references.md#ref-18). The study did not assess production outcomes or learners’ sewing skills. The craft-practice accounts in [\[41\]](references.md#ref-41) come from the author manuscript, and the SIGraDi cases use conference program versions [\[9\]](references.md#ref-9), [\[26\]](references.md#ref-26), [\[27\]](references.md#ref-27), [\[35\]](references.md#ref-35).

Spatial benchmarks also delimit what can be claimed about material advice. In a study of robot planning on two simulators, the diffusion model could change or remove an object, and depth estimates for real scenes could yield noisy point clouds [\[60\]](references.md#ref-60). On the same 400-question subset of a video spatial-reasoning benchmark, Gemini-1.5 Pro scored 48.8% and human evaluators scored 79.2% [\[61\]](references.md#ref-61). Neither result tests whether a maker can infer pressure or moisture from a pot’s profile. An evaluation of that diagnosis requires the relevant clay state and a way to check the proposed explanation.

## 7.4 Toward Mutually Reinforcing Development

We propose mutually reinforcing development as a direction for using AI in craft. AI could give makers more opportunities to investigate material changes, and makers’ judgments could improve subsequent system guidance. ReAct illustrates how a new observation can guide action in text-based tasks [\[62\]](references.md#ref-62). [Table 6](#table-6) shows how a workpiece observation can guide a maker’s next move or inform a robot’s stroke plan.

<a name="table-6"></a>

**Table 6.**  How workpiece observations guide the next physical action

| **Case** | **Information source and timing** | **Who decides and acts next?** |
| --- | --- | --- |
| Wheel throwing [\[6\]](references.md#ref-6) | A camera tracks the vessel profile during shaping. An overlay shows where it departs from the target. | The learner decides how to respond and adjusts the clay by hand. |
| Abstract painting [\[46\]](references.md#ref-46) | The robot’s stroke sequence is set before the painting session. | The artist can start or pause the sequence. The robot replays the strokes, and the artist improvises around them. |
| CoFRIDA [\[47\]](references.md#ref-47) | The system receives the current canvas image and a text instruction before planning strokes. | The system plans strokes to add to the existing marks. The robot executes them on the same canvas. |
| Companion [\[63\]](references.md#ref-63) | A camera captures the sheet after the artist adds lines. Between interventions, the agent uses a simulated drawing. | The agent uses the visual state and the artist’s speech to choose a drawing command. The robot draws on the sheet. |

Companion’s experts assessed a portfolio and interaction videos [\[63\]](references.md#ref-63), and CoFRIDA’s online raters judged how well simulated drawings matched text descriptions [\[47\]](references.md#ref-47). Testing for mutually reinforcing development would require tracking system guidance and maker judgment across projects. If a digital twin supplies workpiece data, the study should report which observations synchronize it with the physical piece and how often [\[64\]](references.md#ref-64), [\[65\]](references.md#ref-65).

The decisions documented in Huayao embroidery [\[10\]](references.md#ref-10) suggest a test in professional practice. Researchers could compare a tool that incorporates makers’ corrections and reasons into later suggestions with the same tool without that record. Across several projects, they could assess how well new suggestions fit the material and local design criteria, and ask makers to adapt an unfamiliar motif without generated guidance. A stronger test would also vary what guidance makers receive during practice to examine whether suggestions grounded in material trials contribute to later independent judgment.
