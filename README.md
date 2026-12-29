# EV-Charging-Platform-Showcase-

# CampusCharge Testing Portfolio

> **Portfolio summary:** A comparison of manually written, Randoop-generated, and AI-assisted tests for a Java campus EV-charging application.

This repository is intended to present the **testing process and results** for an academic software project. The application source code and course-restricted materials are intentionally not included. The project uses fictional campus charging scenarios; no real user, payment, or account data is part of this portfolio.

## What I worked on

- Contributed behavior-focused JUnit tests for application areas including accounts, notifications, reports, events, and reservations.
- Added and reviewed AI-assisted tests, checking that test cases reflected intended behavior rather than accepting generated output without review.
- Compared manually written, AI-assisted, and Randoop-generated suites using JaCoCo and PIT reports.
- Examined mutation results to identify whether tests detected changes to application behavior.

## Test approaches

### Manually written JUnit tests

JUnit 4 tests were written around expected behavior, including normal workflows, invalid requests, boundary conditions, and error paths. Mockito was used where dependencies needed to be isolated or interactions verified. The manual suite is the primary set of tests expressing intended behavior.

### Randoop-generated tests

Randoop generated regression tests by executing the compiled application and recording observed behavior. Generated tests were run separately from the other suites. Their value was assessed by reviewing whether they exercised useful behavior and by comparing their coverage and mutation results; a large generated test count alone was not treated as evidence of strong requirements coverage.

### AI-assisted tests

An AI-assisted tool was used to propose test cases for selected classes and workflows. The generated tests were reviewed and adjusted to use understandable scenarios and meaningful assertions. This review step was important: generated tests can be redundant, miss important cases, or assert incidental behavior rather than a requirement.

### Coverage measurement with JaCoCo

JaCoCo was configured through Maven to report instruction, line, and branch coverage. GUI-related classes, the application entry point, and the sensor simulator window were excluded from the configured coverage report. Each test suite was run independently so its report represented that suite rather than a combined run.

The table below reproduces the documented comparison snapshot. Line and branch coverage are separate metrics; they are **not averaged together**. Percentages are aggregate JaCoCo coverage across the included non-GUI classes, not an unweighted mean of per-class percentages.

| Test suite | Tests run | Line coverage | Branch coverage |
|---|---:|---:|---:|
| Manual JUnit | 632 | 87.7% (2,098 / 2,393) | 72.7% (1,149 / 1,580) |
| Randoop | 10,913 | 37.7% (903 / 2,393) | 19.0% (300 / 1,580) |
| AI-assisted | 217 | **90.8% (2,174 / 2,393)** | **77.0% (1,216 / 1,580)** |

In this recorded run, the manual suite exceeded the stated 85% non-GUI line-coverage target, and the AI-assisted suite exceeded the stated 80% target. The AI-assisted suite had the highest line and branch coverage in this comparison. Randoop produced many more tests but covered fewer lines and branches, illustrating that test quantity does not necessarily mean greater behavioral coverage.

**JaCoCo reports:** [Manual](<img width="1301" height="468" alt="image" src="https://github.com/user-attachments/assets/69ef1c35-9b2e-4879-9197-5aec1dc58302" />
) · [Randoop](<img width="1320" height="442" alt="image" src="https://github.com/user-attachments/assets/85d9684e-4863-4ff2-a178-5f5aaded63c4" />
) · [AI-assisted](<img width="1312" height="487" alt="image" src="https://github.com/user-attachments/assets/6851b8b1-479b-4a00-8702-ab1c45ba1161" />
)

### Mutation testing with PIT

PIT was used to assess test sensitivity to small changes in production behavior. A mutant is considered killed when the tests fail against the changed behavior; a surviving mutant indicates that the tests did not detect that change. The same PIT configuration and target classes were used for each suite in the documented comparison.

| Test suite | Mutated-class line coverage | Mutation coverage | Test strength |
|---|---:|---:|---:|
| Manual JUnit | 86% (1,990 / 2,317) | 80% (1,186 / 1,488) | 91% (1,186 / 1,303) |
| Randoop | 37% (866 / 2,317) | 22% (331 / 1,488) | 68% (331 / 489) |
| AI-assisted | **89% (2,069 / 2,317)** | **84% (1,256 / 1,488)** | 91% (1,256 / 1,385) |

Mutation coverage and test strength use different denominators, so they should be reported as separate PIT metrics. The AI-assisted suite had the highest mutation coverage in this snapshot; manual and AI-assisted test strength were tied at the reported whole-percent precision.

**PIT reports:** [Manual](<img width="1137" height="632" alt="image" src="https://github.com/user-attachments/assets/a6ba2852-bfd0-4340-bc9f-f2354ee1f338" />
) · [Randoop](<img width="1145" height="652" alt="image" src="https://github.com/user-attachments/assets/42b551da-de05-4998-b54d-cfdd7a8be3e1" />
) · [AI-assisted](<img width="1117" height="637" alt="image" src="https://github.com/user-attachments/assets/0a315d72-b995-464e-a8c7-99a807c1562f" />
)

### Small, manually selected mutation exercise

In addition to PIT, five small mutations were introduced one at a time in representative billing, reservation-state, and card-payment behavior. Each suite was run against each mutation, and the original implementation was restored before the final baseline verification.

| Suite | Mutants killed |
|---|---:|
| Manual JUnit | 4 / 5 (80%) |
| Randoop | 1 / 5 (20%) |
| AI-assisted | 5 / 5 (100%) |

This was a small, selected sample rather than a replacement for the broader PIT run. It helped compare how well each suite detected changes to specific expected behaviors.

<!-- Replace the image path with an authorized screenshot committed under screenshots/. -->
![TODO: Test results for the five-mutant manual exercise](<img width="815" height="416" alt="image" src="https://github.com/user-attachments/assets/1153f978-de10-4e8f-9f88-cf0f272d5cd1" />
)

## Running the suites in the original project

The original Maven project uses separate profiles to select one test source folder at a time. These commands require the restricted application repository and are provided here to document the workflow; this public portfolio intentionally does not include that source.

```powershell
# Manually written JUnit suite
mvn clean test

# Randoop-generated regression suite
mvn clean test -Prandoop

# AI-assisted suite
mvn clean test -Pai
```

JaCoCo writes its active report to `target/site/jacoco`. After each run, the report was copied into a suite-specific folder under `reports/` so the three results could be viewed separately.

PIT was run separately for each profile:

```powershell
# Manual
mvn clean test-compile org.pitest:pitest-maven:mutationCoverage

# Randoop
mvn clean test-compile -Prandoop org.pitest:pitest-maven:mutationCoverage

# AI-assisted
mvn clean test-compile -Pai org.pitest:pitest-maven:mutationCoverage
```

## Reflection

Manually written tests make expected outcomes explicit and are useful for documenting business rules. AI-assisted tests can broaden scenario coverage by finding edge cases, but still need human review for correctness, relevance, and redundancy. Randoop can generate many regression cases with comparatively little authoring effort, but generated executions do not necessarily explore important business-rule branches or express why a behavior is correct. Using coverage and mutation analysis together gave a more useful comparison than test counts alone.
