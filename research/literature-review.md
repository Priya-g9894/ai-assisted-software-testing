# Literature Review

## 1. Large Language Models in Software Engineering

Hou et al. carried out a systematic literature review spanning seven years of published work on Large Language Models in software engineering (January 2017 to January 2024), drawing on 395 articles. Software quality assurance was one of several engineering activities covered, alongside how the included studies prepared their data, evaluated their models, and the obstacles they ran into.

**Relevance to this project:** LLM-based software engineering is a broad research area, and software testing forms one part of that landscape.

## 2. LLMs in Software Testing

Wang et al. reviewed 102 studies on the use of LLMs in software testing. Their review identifies test-case preparation and program repair among representative testing-related uses and discusses prompting techniques, supporting techniques, challenges and research opportunities.

**Relevance:** This provides a direct foundation for studying AI-assisted software testing rather than treating AI as a general software-engineering topic.

## 3. LLM-Based Test Case Generation

Tasarsu, Tokmak and Catal completed a 2026 systematic review focused specifically on LLM-based test case generation, drawing on 38 peer-reviewed studies published between 2020 and 2025. Rather than treating LLMs in software engineering broadly, the review narrows in on how these studies built their test-generation datasets, which programming languages they targeted, how outputs were cleaned up before and after generation, how results were evaluated, and how the resulting tests were folded into existing development workflows.

Two threads stand out from their findings. On the positive side, LLM-based approaches were repeatedly shown to generate tests faster and with wider coverage than manual effort. On the more cautionary side, the review points to recurring friction around dataset quality, the extra preprocessing and postprocessing work required, and the difficulty of integrating generated tests smoothly into existing pipelines.

**Relevance:** Test-case generation is a particularly suitable focus for a future empirical study because the quality of generated test cases can be evaluated using explicit criteria.

## 4. Large-Scale Evaluation of LLM-Generated Tests

Ouédraogo et al. reported a large-scale study involving four LLMs, five prompting techniques, 690 Java classes and more than 216,000 generated tests. The study evaluated generated tests using dimensions including correctness, understandability, coverage and test smells, and compared results with EvoSuite.

**Relevance:** This demonstrates that LLM-generated tests can be evaluated systematically rather than only through subjective impressions.

## Synthesis

The literature indicates that AI/LLMs are being actively studied for software-testing tasks. However, useful AI output cannot simply be assumed to be correct. Test quality, evaluation methods, datasets, prompting, integration with existing workflows and human oversight remain important considerations.

For this project, the central research opportunity is therefore not merely:

> "Can AI generate test cases?"

but:

> **"How should AI-generated test cases be reviewed and evaluated before they are trusted as part of a software-testing process?"**
