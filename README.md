# AI-Assisted Software Testing: A Conceptual Framework for Human-AI Collaboration

## Overview

This repository presents a theory-based study of how Artificial Intelligence (AI), particularly Large Language Models (LLMs), can support software testing activities.

The project focuses on **AI-assisted testing rather than fully autonomous testing**. It examines where AI can support activities such as test case preparation, test analysis and test maintenance, while considering the continued role of human testers in reviewing and validating AI-generated outputs.

This is an **independent literature-based research study and conceptual framework**. It does not claim to have conducted a controlled experiment or to have developed a new AI model.

## Motivation

Software testing requires testers to understand requirements, identify positive and negative scenarios, prepare test cases, execute tests and analyse results. Recent research has investigated the use of LLMs in software engineering and software testing, including test case preparation and generation.

The purpose of this project is to organise these ideas into a simple human-AI collaboration framework that can be understood from a practical software-testing perspective.

## Problem Statement

AI can help software testers generate test cases, but the generated test cases may not always be correct or complete. They may include duplicate scenarios or miss important test conditions. Testers still need to review and verify these test cases before using them.

This project aims to understand how AI and human testers can work together and proposes a conceptual framework to support this process.

## Research Questions

- **RQ1:** How are AI and LLMs being applied to software testing activities?
- **RQ2:** What potential benefits are reported for AI-assisted software testing?
- **RQ3:** What limitations and risks affect the reliability of AI-assisted testing?
- **RQ4:** What role should human testers retain when AI is used in testing?
- **RQ5:** What research opportunities remain for evaluating the quality of AI-assisted test generation?

## Scope

The study focuses on:

- AI/LLM-assisted test case preparation and generation
- Test analysis and supporting activities
- Human review of AI-generated testing artefacts
- Test quality considerations
- Benefits, limitations and research gaps

The project does not attempt to build an LLM, train a machine-learning model, or claim experimental performance results.

## Conceptual Framework

The proposed framework is:

**Software Requirement → AI-Assisted Test Generation/Analysis → Human Review → Test Execution → Results & Defects → Feedback → Improved Test Artefacts**

The central idea is that AI can assist testing activities while human testers remain responsible for contextual judgement and validation.

See [`framework/conceptual-framework.md`](framework/conceptual-framework.md).

## Example

A simple requirement such as:

> A customer can log in using a registered email address and password.

can be used to illustrate how an AI system might propose test scenarios and how a tester could review them for relevance, completeness, duplication and correctness.

See [`examples/test-case-generation-example.md`](examples/test-case-generation-example.md).

## Method

This repository uses a narrative literature-review approach for the initial version. The selected literature includes peer-reviewed reviews and studies on LLMs in software engineering and software testing.

The literature is summarised rather than copied. Claims are attributed to the relevant publications.

## Expected Contribution

The intended contribution of this project is a **clear conceptual view of human-AI collaboration in software testing**, with particular attention to test-case quality and human review.

The framework can later be extended into an empirical study comparing AI-generated and human-generated test cases.

## Limitations

- This repository is not a systematic literature review.
- No controlled experiment is claimed.
- No accuracy, coverage or productivity percentages are invented.
- The framework is conceptual and requires empirical validation.

## Possible Future Work

A future empirical study could compare AI-generated and human-generated test cases using measures such as:

- Requirement coverage
- Scenario completeness
- Relevance
- Duplication
- Defect detection capability
- Human review effort

## Author

**Priyadharshini Gangaiyan**

QA Automation Engineer | Software Testing | AI-Assisted Testing

