# 4. Observation and Representation (RQ1)

[Table 4](#table-4) compares what systems receive from a workpiece, an expert record, or a maker and identifies where a network service enters that path.

## 4.1 Measurements During and After Making

A webcam tracked a vessel during shaping [\[6\]](references.md#ref-6), whereas an embroidery classifier labeled stitches in photographs of finished work [\[23\]](references.md#ref-23). StitchFlow recorded a moving crochet hook. The maker marked stitch boundaries and could correct the inferred connections [\[24\]](references.md#ref-24). A photograph preserves the visible stitch. A hook trace preserves movement but leaves the point of insertion partly to inference.

Across eight craft traditions, researchers and makers selected video, sound, heat, or force measurements to suit the gesture [\[25\]](references.md#ref-25). A timber fabrication team rescanned stock in its fixture before machining. A language model helped develop the scripts [\[26\]](references.md#ref-26). A clay-printing controller consulted wind speed only after detecting a tear on the visible layer [\[27\]](references.md#ref-27).

Satori inferred a user’s goal from camera frames, speech, and assistance history [\[28\]](references.md#ref-28). ProMemAssist streamed wearable audio and images [\[29\]](references.md#ref-29), and SensorChat used phone and watch records [\[30\]](references.md#ref-30). Knowing what a person was doing can still leave the state of the material unresolved.

## 4.2 Expert Records, Maker Input, and Model Outputs

An apprentice’s question retrieved annotated glassblowing footage [\[7\]](references.md#ref-7). [Fig. 2](#fig-2) compares this route with live shape comparison on the wheel, where some learners used expert videos to infer how much water or pressure to apply [\[6\]](references.md#ref-6). An expert recording needs interpretation even before a learner sees it. All 25 studies addressing expert capture in a review of sensor-based and augmented-reality training used manual interpretation between recording and training [\[31\]](references.md#ref-31).

<a name="fig-2"></a>

![Two information paths. The live clay outline supports shape comparison and an overlay in wheel-throwing. A remote service generates text suggestions. In glassblowing, a question and earlier expert records support retrieval using remote embeddings and an answer linked to its source.](figures/rq1-information-paths.svg)

**Fig. 2.**  Information paths, timing, and remote services for shape-based guidance in wheel-throwing [\[6\]](references.md#ref-6) and retrieval-based guidance in glassblowing [\[7\]](references.md#ref-7).

Filigree photographs [\[32\]](references.md#ref-32) and knit images [\[33\]](references.md#ref-33) shaped what generators could propose. Bold lines guided machine strokes [\[34\]](references.md#ref-34), sketches guided designs for laser cutting [\[35\]](references.md#ref-35), and written crochet patterns supplied input for executable notation [\[36\]](references.md#ref-36). In found-object drawing, the photograph and initial sketch informed a composition. Subsequent marks fell outside the input image [\[37\]](references.md#ref-37).

A rendered weave can depict a structure a bamboo master would question [\[38\]](references.md#ref-38). In CrochetBench, the best commercial models produced executable project-level programs in only 5–8% of cases. Among programs that ran, mean image similarities by model ranged from 0.14 to 0.22 [\[39\]](references.md#ref-39). A stippling simulator rendered indentations from specified angles and forces [\[19\]](references.md#ref-19). A material trial would test the behavior of the bamboo, yarn, or metal.

## 4.3 Network Functions and Limits of Observation

[Table 4](#table-4) locates remote processing at the stage where it was documented. An apprentice can consult an expert record before practice. Advice generated for moving clay must reach the potter before the wall changes.

<a name="table-4"></a>

**Table 4.**  Information sources, representations, and reported network roles in selected cases

| Study | Input and timing | Output | Network or processing role |
| --- | --- | --- | --- |
| Wheel throwing [\[6\]](references.md#ref-6) | Webcam profile during shaping | Shape comparison and text suggestions | OpenAI service generates text. Servers relay results. |
| Glassblowing [\[7\]](references.md#ref-7) | Current question and prior expert video | Explanation linked to a video segment | Remote document embeddings and local Moodle interface. Final answer service unreported. |
| Ceramic design [\[8\]](references.md#ref-8) | Prompt and reference image before making | Design alternatives | DALL·E 3 via ChatGPT Plus, March–October 2024. |
| Filigree [\[32\]](references.md#ref-32) | Prompts and curated filigree images | Two-dimensional patterns | Locally deployable model. Study deployment unreported. |
| Crochet, adjacent [\[24\]](references.md#ref-24) | Hook motion and foot-pedal markers | Stitch labels and inferred connections | Sensor data relayed to interface. Internet role unreported. |
| Cantonese embroidery, adjacent [\[23\]](references.md#ref-23) | Photographs after stitching | Segmented surface and stitch labels | Server used in experiments. Workshop deployment unreported. |
| Timber fabrication, adjacent [\[26\]](references.md#ref-26) | Scan of stock and rescan in fixture | Adjusted machining geometry | Third-party model helped develop scripts. Network role in machining unreported. |
| Clay printing, adjacent [\[27\]](references.md#ref-27) | Layer image and wind reading after a defect flag | Parameter adjustments | Local equipment and controller. Internet role unreported. |

Neither the wheel nor the glassblowing study measured response delay or described what guidance survived a lost connection [\[6\]](references.md#ref-6), [\[7\]](references.md#ref-7). SensorChat reported mean response times of 2.3 s in the cloud and 10.0 s on an embedded device [\[30\]](references.md#ref-30). Two Satori participants noticed intermittent network delay [\[28\]](references.md#ref-28). A sub-20 ms target for head-motion-to-display updates concerns another interval [\[40\]](references.md#ref-40). To evaluate in-process advice, a study must time the observation and the arrival of guidance against the maker’s opportunity to act.

A craft practitioner tested colors on the material because a photograph concealed the inner petals of a flower bud [\[41\]](references.md#ref-41). RoPotter combined depth views to estimate vessel shape [\[42\]](references.md#ref-42). SculptDiff used point clouds before and after each grasp because the gripper obscured contact [\[20\]](references.md#ref-20). A clear outline still leaves open what happened under the maker’s fingers.

Polanyi’s probe offers a way to interpret sensing in practice. A user learns to feel the surface at the tip through pressure at the hand [\[13, pp. 12–13\]](references.md#ref-13). Ingold describes how guided observation educates attention [\[17, pp. 1–2\]](references.md#ref-17). A thermal image of metal might similarly help a maker relate color and resistance to temperature. A learner could predict the next change and use the reading to check it. An experienced maker could investigate an unfamiliar alloy. Testing whether such measurements expand perception requires observing which cue the maker recognizes on another piece.
