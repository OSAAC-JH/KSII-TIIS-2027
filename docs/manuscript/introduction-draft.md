# 1. Introduction

## 1.1 Research Background and Motivation

The development of generative artificial intelligence (GenAI) has expanded the ways in which digital systems can produce and communicate information. The introduction of the Transformer architecture in 2017 established an attention-based approach to sequence modeling [1], while subsequent work on denoising diffusion models demonstrated a different approach to generating images through the reversal of a gradual noising process [2]. Alongside advances in generation, retrieval-augmented generation (RAG) connected language generation with external document collections [3], and visual instruction tuning combined image inputs with language models to support multimodal interaction [4]. Together, these developments have created opportunities for systems to draw on text, images, and retrieved information when supporting activities that involve both communication and visual interpretation. Their practical value, however, depends on the information available to a system and on the context in which its outputs are interpreted and used.

The potential and limitations of GenAI in immersive learning have been discussed in a previous survey of inclusive extended reality (XR) applications for aging and creative communities [5]. Physical craft education and practice introduce a related set of questions in which digital information must be interpreted in relation to a maker's actions and a changing material. For example, an AI-augmented mixed-reality system for wheel-throwing compared the visible shape of clay with a target form and generated suggestions during practice; participants nevertheless identified situations involving water, hand pressure, and wheel speed that were not adequately reflected in the shape-based feedback [6]. In another approach, a cross-modal RAG system connected questions with annotated expert glassblowing material, but its initial evaluation concerned retrieval using a small collection and synthetic queries rather than changes in learners' skills [7]. These examples illustrate distinct sources of information: an observation of the current work and a record of prior expert practice. Neither source alone establishes that a system can fully understand a maker's intention or the condition of a material.

The interpretation of material variation also requires attention to the purpose of the work. In a practice-based study of ceramic design, generated images supported the exploration of alternatives, while the maker selected and adapted designs to the constraints of physical production [8]. In a brass machining case using AI-assisted coding, the maker observed successive tool marks and adjusted machining paths so that the resulting interference patterns contributed to the intended visual composition [9]. Such cases suggest that a change in a surface cannot be treated as an error solely because it differs from an expected form: its significance also depends on material behavior and the maker's aesthetic or functional intention. Accordingly, an assessment of AI support in craft should consider not only what information a system can access, but also the grounds on which advice is produced and the decisions that remain with the maker.

An educational assessment requires a further distinction between performance during assisted practice and learning that can be retained or transferred to another situation. The learning literature has shown that observable performance during acquisition does not necessarily indicate durable learning [10]. Consequently, a report of useful feedback or a successful outcome with assistance should be examined alongside the study's evaluation conditions before conclusions are drawn about independent understanding or judgment. These considerations motivate a critical review of how internet-connected GenAI systems may support human making while respecting the situated nature of craft knowledge and the role of human decision-making.

## 1.2 Research Questions

This review focuses on GenAI-supported systems that can provide information or feedback during physical craft activities. Internet connectivity is considered in relation to its specific role, such as access to a remote model or retrieval from an external collection, rather than assumed to be a property of every system. Related non-GenAI or digitally mediated fabrication studies are considered as comparisons where they clarify material observation, human judgment, or evaluation. The review is guided by the following questions:

- **RQ1:** What information about makers' actions, material states, and intentions do the systems capture, retrieve, or infer?
- **RQ2:** What evidence supports their advice, and how are decisions to correct, preserve, or extend a variation distributed between the system and the maker?
- **RQ3:** What evidence is available for performance with assistance and for independent understanding, judgment, retention, or transfer?

## 1.3 Objectives and Organization

The review has three related objectives. First, it aims to distinguish information observed during making from information retrieved from prior sources or inferred by a model. Second, it examines the connection between feedback, material constraints, and the maker's decisions, including cases in which a variation may be preserved rather than corrected. Third, it considers the evidence used to evaluate both assisted performance and learning beyond the immediate task. Together, these objectives provide a basis for discussing responsible AI integration in craft education and practice, including the transparency of evidence, the limits of feedback, and the preservation of human agency.

The remainder of this paper is organized as follows. Section 2 introduces the background and scope of the review, and Section 3 describes its review methodology. Sections 4, 5, and 6 address RQ1, RQ2, and RQ3, respectively. Section 7 integrates the findings and discusses implications for responsible AI integration, and Section 8 concludes the paper.

## References for this Introduction

Reference numbers are provisional and follow first appearance in the current draft. The canonical register and stable identifiers are in [reference-inventory.md](reference-inventory.md); numbering must be regenerated when the manuscript changes.

[1] A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez, Ł. Kaiser, and I. Polosukhin, “Attention Is All You Need,” in *Advances in Neural Information Processing Systems*, vol. 30, 2017. [Full text](https://proceedings.neurips.cc/paper/7181--attention-is-all-you-need.pdf).

[2] J. Ho, A. Jain, and P. Abbeel, “Denoising Diffusion Probabilistic Models,” in *Advances in Neural Information Processing Systems*, vol. 33, 2020. [Full text](https://proceedings.neurips.cc/paper_files/paper/2020/file/4c5bcfec8584af0d967f1ab10179ca4b-Paper.pdf).

[3] P. Lewis et al., “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks,” in *Advances in Neural Information Processing Systems*, vol. 33, 2020. [Full text](https://papers.neurips.cc/paper_files/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf).

[4] H. Liu, C. Li, Q. Wu, and Y. J. Lee, “Visual Instruction Tuning,” in *Advances in Neural Information Processing Systems*, vol. 36, 2023. [Article (CrossRef Link)](https://doi.org/10.52202/075280-1516).

[5] J. H. Lee and J. Lee, “Generative AI Features and Limitations in Support of Inclusive XR Immersive Learning Environments for Aging and Creative Community Applications,” *KSII Transactions on Internet and Information Systems*, vol. 20, no. 4, pp. 2161–2190, 2026. [Article (CrossRef Link)](https://doi.org/10.3837/tiis.2026.04.027).

[6] H. Ji, P. Hu, and D. EL-Zanfaly, “Reshaping Craft Learning: Insights from Designing an AI-Augmented MR System for Wheel-Throwing,” in *Proc. ACM Designing Interactive Systems Conference*, pp. 2549–2573, 2025. [Article (CrossRef Link)](https://doi.org/10.1145/3715336.3735844).

[7] T. Akbas, A. Glushkova, and S. Manitsaris, “Cross-Modal Retrieval-Augmented Generation for Craft Gestures Learning: Enabling Dialogue with Multimodal Pedagogical Contents,” in *Proc. 10th International Conference on Movement and Computing*, pp. 1–5, 2026. [Article (CrossRef Link)](https://doi.org/10.1145/3802842.3802892).

[8] S. Fışgın Korkmaz, “Ceramic Design and the Role of Generative AI: A Practice-Based Exploration,” *Arts*, vol. 15, no. 11, art. 252, 2026. [Article (CrossRef Link)](https://doi.org/10.3390/arts15110252).

[9] B. Min, “Algorithmic Waves and Physical Moiré: Time-Parametric Generative Design and the Dialectic of Digital Craftsmanship,” SIGraDi 2026, Santiago, Chile, 2026. [Conference program paper, ID 140](https://submission2026.sigradi.org/openconf/modules/request.php?action=view.php&file=1%2F140.pdf&id=140&module=oc_program). DOI and final proceedings pagination to be verified.

[10] N. C. Soderstrom and R. A. Bjork, “Learning Versus Performance: An Integrative Review,” *Perspectives on Psychological Science*, vol. 10, no. 2, pp. 176–199, 2015. [Article (CrossRef Link)](https://doi.org/10.1177/1745691615569000).
