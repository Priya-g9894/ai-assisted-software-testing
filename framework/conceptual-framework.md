# Conceptual Framework

## Human-AI Collaboration in Software Testing

The proposed framework treats AI as an assistant within the testing process rather than as an autonomous replacement for the tester.

```text
                    SOFTWARE REQUIREMENT
                            |
                            v
                 AI-ASSISTED GENERATION
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
          Positive       Negative       Edge /
          scenarios      scenarios      boundary
              |             |             |
              +-------------+-------------+
                            |
                            v
                      HUMAN REVIEW
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
          Relevant      Duplicate      Incorrect /
          & useful       / low-value    unsupported
             |              |              |
             +--------------+--------------+
                            |
                            v
                     TEST EXECUTION
                            |
                            v
                  RESULTS / DEFECTS
                            |
                            v
                        FEEDBACK
                            |
                            v
                  IMPROVED TEST ARTEFACTS
```

## Core Principle

The framework proposes a **human-in-the-loop** approach.

AI can support generation and analysis, but the tester reviews the output before it becomes part of the testing process.

## Why Human Review Matters

Software testing is strongly dependent on:

- Business requirements
- Domain knowledge
- Risk
- Expected behaviour
- User context
- System constraints

These factors can require judgement beyond simply generating plausible test cases.

## Future Validation

The framework should eventually be validated through an empirical study. Possible measures include coverage, correctness, relevance, duplication and review effort.
