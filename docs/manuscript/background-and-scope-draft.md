# 2. Analytical Framework

This section defines the concepts we use to compare AI support across craft tasks and evaluation designs. Section 2.1 defines in-process feedback and distinguishes the sources of information on which guidance can draw. Section 2.2 describes the functions that internet connectivity can serve in a craft workflow. Section 2.3 presents the framework in **Fig. 1**, which links these elements to the three research questions. Section 3 translates the framework into selection criteria and extraction fields, and Sections 4–6 apply it to the reviewed studies.

## 2.1 In-Process Feedback and Its Information Sources

We use *in-process feedback* for guidance that draws on information about the current task and reaches the maker during physical work, in time to inform the next action. A measurement of the work or a maker's description can supply that information. Guidance can also draw on expert records relevant to the task. Timing separates in-process feedback from other support in the same system. The wheel-throwing system, for example, provided corrections during practice and also generated summaries with suggestions on the final clay shape for the next attempt [6].

Each source gives access to different aspects of the work. The wheel-throwing system captured the clay outline with a webcam and compared it with a stored target shape [6]. Participants reported that the shape-based feedback lacked explicit information about water, hand pressure, and wheel speed [6]. Some participants inferred appropriate water use, speed, and pressure from expert videos in the same system [6]. The glassblowing system responds to questions that apprentices ask during independent study and retrieves annotated expert video and teaching material [7]. It draws on previously documented practice rather than an observation of the learner's current movement. Under RQ1, we therefore compare the information a system obtains with the states and actions its advice addresses.

## 2.2 Internet Connectivity in Craft Workflows

Internet connectivity can give a workflow access to remote models or repositories and let makers and instructors exchange information. We examine which function each reported connection supports. In the wheel-throwing system, the program that evaluates the clay shape generates text suggestions through the OpenAI application programming interface (API), and servers send the results to the mixed-reality application [6]. In the glassblowing prototype, a local Moodle plugin provides the dialogue interface, and the retrieval pipeline obtains document embeddings through the Infomaniak AI API [7].

Neither report measures response delay or the effect of a lost connection on guidance. We record connectivity for each function and mark deployment details that a report omits as *unreported*. An unreported detail is not treated as evidence of either remote or local processing.

## 2.3 Framework for Analysis

**Fig. 1** links information sources to system advice, maker judgment, and evaluation. The three groups correspond to RQ1, RQ2, and RQ3. The maker can observe the material directly and decide whether to correct, preserve, or extend a variation. The criterion for that decision can differ between system and maker. The wheel-throwing overlay marked where the clay should be pushed inward or pulled outward to match the target shape [6]. In the brass machining case, the maker examined the surface after each of nine finishing passes and adjusted the cutting angle and stepover (the lateral spacing between adjacent tool paths) so that the interference pattern served the intended composition [9]. RQ2 accordingly asks who sets the criterion, which component applies it, and who decides how to act.

The dashed arrow shows how a maker's action can change the material state that the maker or system observes next. The evaluation panel covers assisted performance, independent judgment, retention, and transfer. Performance observed during practice can be an unreliable indicator of durable learning [10]. For RQ3, we record whether a study assessed outcomes with assistance, without assistance, or after a delay. Fig. 1 is an analytical tool: it does not depict study results, system evaluations, or screening counts.

![Information from the current task, expert records, and maker input may support system guidance. Makers also observe the work directly. Their decisions can change the work, while evaluation examines assisted performance and independent learning.](figures/craft-feedback-framework.svg)

**Fig. 1.** Conceptual framework for reviewing AI support in physical craft.
