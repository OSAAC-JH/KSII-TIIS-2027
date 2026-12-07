# 2. Analytical Framework

This section defines the concepts we use to compare AI support across craft tasks and evaluation designs: in-process feedback and its information sources (Section 2.1), the functions of internet connectivity (Section 2.2), and the framework in **Fig. 1**, which links these elements to the three research questions (Section 2.3). Section 3 translates the framework into selection criteria and extraction fields, and Sections 4–6 apply it to the reviewed studies.

## 2.1 In-Process Feedback and Its Information Sources

We use *in-process feedback* for guidance that draws on information about the current task and reaches the maker during physical work, in time to inform the next action. Timing distinguishes it from other support within the same system: the wheel-throwing system provided corrections during practice but also generated summaries with suggestions on the final clay shape for the next attempt [6].

Information about the current task can come from a measurement of the work or from the maker's own description; guidance can also draw on expert records relevant to the task. Each source reaches different aspects of the work. The wheel-throwing system captured the clay outline with a webcam and compared it with a stored target shape [6]. Participants reported that this shape-based feedback lacked explicit information about water, hand pressure, and wheel speed, but some inferred appropriate water use, speed, and pressure from expert videos in the same system [6].

The glassblowing system instead answers questions that apprentices ask during independent study by retrieving annotated expert video and teaching material [7]. It draws on documented practice, not on an observation of the learner's current movement. For RQ1, we therefore compare the information a system obtains with the states and actions its guidance addresses.

## 2.2 Internet Connectivity in Craft Workflows

Internet connectivity can give a workflow access to remote models or repositories and let makers and instructors exchange information. We examine which function each reported connection supports. In the wheel-throwing system, the shape-evaluation program generates text suggestions through the OpenAI application programming interface (API), and servers send the results to the mixed-reality application [6]. In the glassblowing prototype, a local Moodle plugin provides the dialogue interface, and the retrieval pipeline obtains document embeddings through the Infomaniak AI API [7].

Neither report measures response delay or how a lost connection affects guidance. We record connectivity for each function and mark omitted deployment details as *unreported*. We do not treat an unreported detail as evidence of either remote or local processing.

## 2.3 Framework for Analysis

**Fig. 1** links information sources to system guidance, maker judgment, and evaluation; the three groups correspond to RQ1, RQ2, and RQ3. The maker can observe the material directly and decide whether to correct, preserve, or extend a variation. The dashed arrow shows how that action can change the material state that the maker or system observes next.

System and maker can apply different criteria to the same variation. The wheel-throwing overlay marked where the learner should push the clay inward or pull it outward to match the target shape [6]. In the brass machining case, the maker examined the surface after each of nine finishing passes and adjusted the cutting angle and stepover (the lateral spacing between adjacent tool paths) so that the interference pattern served the intended composition [9]. For RQ2, we therefore examine who sets the criterion, which component applies it, and who decides how to act.

The evaluation panel separates assisted performance from independent judgment, retention, and transfer, because performance observed during practice can be an unreliable indicator of durable learning [10]. For RQ3, we record whether a study assessed outcomes with assistance, without assistance, or after a delay. Fig. 1 is an analytical tool: it does not depict study results, system evaluations, or screening counts.

![Information from the current task, expert records, and maker input may support system guidance. Makers also observe the work directly. Their decisions can change the work, while evaluation examines assisted performance and independent learning.](figures/craft-feedback-framework.svg)

**Fig. 1.** Conceptual framework for reviewing AI support in physical craft.
