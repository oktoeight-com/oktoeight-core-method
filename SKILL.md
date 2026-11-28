---
name: oktoeight-core-method
description: Assess, classify, and prioritize projects with the CORE Method. Use when defining a project record, calculating its cost, duration, score, 36-month Net Value, and Efficiency, assigning its strategic and financial classification, or comparing it with projects in the same classification.
---

# CORE Method

## Invocation and scope

Use this skill when a user asks to define, assess, classify, compare, or prioritize a project with CORE. CORE stands for Confidence, Outcome, Return, and Effort.

CORE assesses projects. It does not assign people or calendar dates. Apply it to one project at a time. For comparisons, assess each project separately and compare Project Score only among projects in the same classification.

This skill works independently. Do not require another skill to complete a CORE assessment. Apply the conditional routing rules at the end when another Oktoeight method fits the user's need better.

## Required record

The completed record must contain every field in this table.

| Field | Requirement |
| --- | --- |
| Project Name | Use a clear, unique name. |
| Audience | Enter exactly `Internal` or `External`. |
| Description | State the intended result, scope, and important exclusions. |
| Created By | Name the person who created the record. |
| 1 FTE Balanced Cost | Enter a daily cost greater than 0 and declare one currency. |
| Direct Cost | Enter the total non-labor cost to deliver the project, such as equipment, materials, fabrication, licenses, external services, or charges incurred during delivery, in the declared currency. Do not repeat a cost that 1 FTE Balanced Cost already covers. Enter `0` when there is none. The value must be greater than or equal to 0. |
| Confidence | Enter an integer from 1 to 5 using the Confidence anchors. |
| Outcome | Enter an integer from 1 to 5 using the Outcome anchors. |
| Urgency | Enter exactly `0.5`, `1`, or `2`. |
| Work Days | Enter total effort as a number greater than 0. |
| Required FTE | Enter assigned capacity as a number greater than 0. |
| Wait Time | Enter a number of work days greater than or equal to 0. Use `0` when there is no wait. |
| Monthly Benefit | Enter the expected monthly value after delivery, less any recurring cost the project adds, in the same currency as 1 FTE Balanced Cost. The value can be negative when the recurring cost is greater than the value. |
| Conclusion | State the classification, main evidence, principal uncertainty, and recommended action in a short conclusion. |

Record the basis for the 1 FTE Balanced Cost, Work Days, and Monthly Benefit estimates, and for any nonzero Direct Cost or Wait Time, and the evidence for the selected Confidence, Outcome, and Urgency. Do not invent a basis, evidence, or a missing value. The only default is Wait Time of `0`.

## Score anchors

Select the one anchor that best matches the evidence. Do not average two anchors.

| Score | Confidence anchor | Outcome anchor |
| --- | --- | --- |
| 1 | The method or technology is unproven for this scope. Major feasibility questions remain. | The result is a minor improvement with no clear link to a required objective. |
| 2 | Material feasibility questions remain, and there is little evidence from comparable work. | The result is useful, but its link to a required objective is weak. |
| 3 | The project appears feasible, but delivery requires research, testing, or new learning. | The result provides a significant improvement linked to a current objective. |
| 4 | Comparable work has been delivered, and the remaining risks are limited and understood. | The result is material to a current objective or commitment. |
| 5 | The work is routine for this scope, and the delivery risks are known. | Failure to deliver prevents a critical objective or obligation. |

Urgency is a multiplier. Select exactly one permitted value.

| Urgency | Use when |
| --- | --- |
| 0.5 | No fixed external deadline with a material consequence applies, and deferral has no material consequence in the relevant planning period. |
| 1 | No fixed external deadline with a material consequence applies, and deferral has a material consequence in the relevant planning period. |
| 2 | A fixed regulatory, contractual, or other external deadline has a material consequence. |

## Procedure and calculations

1. Define one project with a clear result, scope, and exclusions.
2. Enter every required input. Record the basis for the 1 FTE Balanced Cost, Work Days, and Monthly Benefit estimates, and for any nonzero Direct Cost or Wait Time.
3. Select Confidence, Outcome, and Urgency from their defined values, and record the evidence for each selection.
4. Calculate and retain each value with these formulas:

   ```text
   Total Cost = (Work Days × 1 FTE Balanced Cost) + Direct Cost
   Duration = (Work Days ÷ Required FTE) + Wait Time
   Project Score = (Confidence + Outcome) × Urgency
   36-month Net Value = (Monthly Benefit × 36) − Total Cost
   Efficiency = 36-month Net Value ÷ Work Days
   ```

5. Do not default a currency. Use the user's consistently declared currency throughout the record, including Direct Cost, Total Cost, Monthly Benefit, 36-month Net Value, and Efficiency. Express Efficiency as currency per work day. Express Wait Time and Duration in work days. Count the 36 months of Monthly Benefit from delivery, not from the start of work.
6. Mark the project **High Strategic** when Outcome is at least 4. Mark it **High Financial** only when 36-month Net Value is greater than 0. A 36-month Net Value of 0 is not High Financial.
7. Assign the classification in this order:

   | High Strategic | High Financial | Classification |
   | --- | --- | --- |
   | Yes | Yes | Unicorn |
   | No | Yes | Cash Cow |
   | Yes | No | Strategy |
   | No | No | Distraction |

8. Use Project Score to rank projects only within the same classification. A score greater than 10 is the high-priority target. A score of 10 does not meet that target, so only a project with Urgency `2` can exceed it. Project Score does not change the classification.
9. Write the Conclusion. Retain enough arithmetic and source information for another person to reproduce the result.

Recalculate the complete record when any input changes. Do not preserve a classification or rank from an older calculation.

## Refusal behavior

Refuse to classify or rank a record when:

- Audience is not exactly `Internal` or `External`;
- a currency is missing or the monetary inputs use different currencies;
- a score, multiplier, or numeric input is outside its permitted values;
- the scope is too vague to estimate Work Days;
- an estimate has no stated basis (a Wait Time or Direct Cost of `0` needs none), or a Confidence, Outcome, or Urgency selection has no stated evidence; or
- the recorded outputs do not match the formulas.

Return the record for correction. Identify each field that prevents classification or ranking and state the permitted value or required evidence. Do not invent missing values. The only default is Wait Time of `0`.

## Output contract

For a valid assessment, return one reproducible project record containing:

1. all required record fields;
2. the stated basis for 1 FTE Balanced Cost, Work Days, Monthly Benefit, and any nonzero Direct Cost or Wait Time, and the evidence for Confidence, Outcome, and Urgency;
3. the arithmetic for Total Cost, Duration, Project Score, 36-month Net Value, and Efficiency;
4. the declared currency, Efficiency expressed as currency per work day, and Wait Time and Duration in work days;
5. High Strategic and High Financial as `Yes` or `No`;
6. the classification: `Unicorn`, `Cash Cow`, `Strategy`, or `Distraction`;
7. whether Project Score is greater than 10; and
8. the short Conclusion with the classification, main evidence, principal uncertainty, and recommended action.

For a comparison, show each project as a separate complete record. Rank Project Score only within each classification. Do not create one ranking across classifications.

For a refused assessment, return the record for correction with the blocking fields and reasons. Do not provide a classification or rank.

## Conditional routing

CORE is complete without any other skill. Never require a sibling skill to complete a CORE assessment.

Route work to another installed Oktoeight skill only when its method fits the user's need better:

- If the user needs to structure a help, approval, or decision request because a concrete blocker exists, use `oktoeight-case-method`.
- If the user needs to test whether a meeting is needed or to prepare a decision meeting and its pre-read, use `oktoeight-fast-method`.

If the better-fitting skill is not installed, do not pretend to run it or invent its output. Complete the CORE work that is in scope. Otherwise, explain why CORE does not apply and name the better-fitting method. Do not route ordinary CORE assessment, classification, or prioritization work to another skill.
