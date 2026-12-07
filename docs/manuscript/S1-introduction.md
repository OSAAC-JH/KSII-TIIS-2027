# 1. Introduction

## 1.1 Research Background and Motivation

Generative artificial intelligence (GenAI) can support craft through design generation, access to instructional sources, and dialogue about images. The Transformer introduced an attention-based architecture for sequence modeling [1], and denoising diffusion models generated images by reversing a gradual noising process [2]. Retrieval-augmented generation (RAG) allows a language model to draw on retrieved documents [3], while visual instruction tuning enables a model to respond to questions about images [4]. In physical craft, the usefulness of these capabilities depends on what a system can observe about the work and what the maker needs to decide.

The potential and limitations of GenAI in immersive learning have been discussed in a previous survey of inclusive extended reality (XR) applications for aging and creative communities [5]. Physical craft education and practice introduce a related set of questions in which digital information must be interpreted in relation to a maker's actions and a changing material. For example, an AI-augmented mixed-reality system for wheel-throwing compared the visible shape of clay with a target form and generated suggestions during practice; participants nevertheless identified situations involving water, hand pressure, and wheel speed that were not adequately reflected in the shape-based feedback [6]. In another approach, a cross-modal RAG system connected questions with annotated expert glassblowing material, but its initial evaluation concerned retrieval using a small collection and synthetic queries rather than changes in learners' skills [7]. These examples illustrate distinct sources of information: an observation of the current work and a record of prior expert practice. Neither source alone establishes that a system can fully understand a maker's intention or the condition of a material.

The interpretation of material variation also requires attention to the purpose of the work. In a practice-based study of ceramic design, generated images supported the exploration of alternatives, while the maker selected and adapted designs to the constraints of physical production [8]. In a brass machining case using AI-assisted coding, the maker observed successive tool marks and adjusted machining paths so that the resulting interference patterns contributed to the intended visual composition [9]. Such cases suggest that a change in a surface cannot be treated as an error solely because it differs from an expected form: its significance also depends on material behavior and the maker's aesthetic or functional intention. Accordingly, an assessment of AI support in craft should consider not only what information a system can access, but also the grounds on which guidance is produced and the decisions that remain with the maker.

An educational assessment requires a further distinction between performance during assisted practice and learning that can be retained or transferred to another situation. The learning literature has shown that observable performance during acquisition does not necessarily indicate durable learning [10]. Consequently, a report of useful feedback or a successful outcome with assistance should be examined alongside the study's evaluation conditions before conclusions are drawn about independent understanding or judgment. These considerations motivate a critical review of how internet-connected GenAI systems may support human making while respecting the situated nature of craft knowledge and the role of human decision-making.

## 1.2 Research Questions

This review examines how GenAI supports physical craft, from design to guidance during making. Three questions guide the review.

- **RQ1:** What information about makers' actions, material states, and intentions do the systems capture, retrieve, or infer?
- **RQ2:** What evidence supports their guidance, and how are decisions to correct, preserve, or extend a variation distributed between the system and the maker?
- **RQ3:** What evidence is available for performance with assistance and for independent understanding, judgment, retention, or transfer?

## 1.3 Objectives and Organization

The review links the information a system can access to the guidance it gives, the decisions open to the maker, and the outcomes a study measures. Comparing these links across tasks and evaluation designs clarifies which uses of GenAI the evidence supports and where further evaluation is needed for craft education and practice.

The remainder of this paper is organized as follows. Section 2 presents the analytical framework, and Section 3 describes the review methodology. Sections 4, 5, and 6 address RQ1, RQ2, and RQ3, respectively. Section 7 integrates the findings and discusses implications for responsible AI integration, and Section 8 concludes the paper.
