# Example: AI-Assisted Test Case Generation

## Requirement

> A customer can log in using a registered email address and password.

## Human Tester Perspective

A tester may identify scenarios such as:

1. Valid registered email and valid password.
2. Invalid email or password.
3. Empty email field.
4. Empty password field.
5. Invalid email format.
6. Authentication flow behaves as specified.
7. Password input follows the defined password policy.
8. Successful login takes the customer to the expected page.

These examples are illustrative and are not presented as an exhaustive test suite.

## AI-Assisted Approach

An LLM could be asked to generate test scenarios from the same requirement.

The generated output should then be reviewed against criteria such as:

| Criterion | Question |
|---|---|
| Relevance | Does the test relate to the requirement? |
| Correctness | Is the expected behaviour technically/business-wise valid? |
| Completeness | Does it cover important scenarios? |
| Duplication | Does it repeat another test? |
| Unsupported assumptions | Does it introduce behaviour not defined by the requirement? |

## Human-in-the-Loop Process

```text
Requirement
    |
    v
AI-generated scenarios
    |
    v
Human tester review
    |
    +--> Accept
    |
    +--> Modify
    |
    +--> Reject
    |
    v
Approved test cases
```

## Research Opportunity

A future study could generate test cases from a defined set of requirements and compare them with test cases created by experienced testers.

The purpose would not be to prove that AI is better or worse. Instead, the study would measure **where AI-generated tests are useful, where they require modification, and what types of scenarios are commonly missed or duplicated**.

No experimental results are claimed in this repository.
