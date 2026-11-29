# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.1] - 2026-11-29

### Changed
- The framework table now shows each attribute name with a bold initial (**C**onfidence), as the CASE and FAST tables do.

## [1.3.0] - 2026-11-28

To upgrade a 1.2.0 record, apply the requirements below.

### Added
- A required Direct Cost input for the non-labor cost to deliver the project, such as equipment, materials, fabrication, licenses, or external services.

### Changed
- Total Cost is now `(Work Days × 1 FTE Balanced Cost) + Direct Cost`.
- Monthly Benefit is now the value after delivery, net of any recurring cost the project adds, and can be negative. The 36 months of benefit are counted from delivery.
- State the basis for the 1 FTE Balanced Cost, Work Days, and Monthly Benefit estimates and for any nonzero Direct Cost or Wait Time, and record the evidence for each Confidence, Outcome, and Urgency selection. A missing basis or missing evidence blocks classification.
- The worked example now has a 2,000 USD Direct Cost, so Total Cost is 20,000 USD, 36-month Net Value is 160,000 USD, and Efficiency is 8,000 USD per work day.

## [1.2.0] - 2026-11-28

The CORE, CASE, and FAST Methods now share one version number.

### Changed
- Clarified the Urgency anchors so each project fits exactly one value: `2` when a fixed external deadline has a material consequence; otherwise `1` when deferral has a material consequence in the relevant planning period, and `0.5` when it does not.
- The worked example now states the material consequence behind its Urgency of `2`.
- Wait Time and Duration are now stated in work days, the same unit as Work Days.
- Stated that only a project with Urgency `2` can exceed the Project Score target of 10.
- The worked example's Conclusion now names its principal uncertainty, as the required record asks.
- Aligned the Related methods, Conditional routing, License, and worked-example currency wording with the CASE and FAST Methods.
- Contribution rules now require `SKILL.md` to match the README.

## [1.1.1] - 2026-08-29

### Changed
- Replaced the NOK worked example with a realistic USD example while retaining the currency-neutral method.

## [1.1.0] - 2026-08-29

### Added
- Added a standalone Agent Skill for applying the CORE Method in Agent Skills-compatible clients.

## [1.0.0] - 2026-08-29

### Added
- A required project record with Audience, declared balanced cost, Wait Time, Monthly Benefit, calculated fields, and a concise Conclusion.
- Complete score anchors, input constraints, and reproducible NOK arithmetic in the worked example.

### Changed
- Classification now uses explicit strategic and 36-month net-value thresholds for Unicorn, Cash Cow, Strategy, and Distraction.
- Project Score now ranks projects only within the same classification, with scores greater than 10 as the high-priority target.
- Cost, duration, net value, and efficiency now use one defined set of formulas without a weekend term.

### Removed
- Checked By and Approved By fields, responsibility roles, scheduling approval, the undefined Avoid value, and software-service rhetoric.

## [0.2.0] - 2026-01-04

### Added
- "Urgency Score" mechanism to the prioritization logic and Project Assessment.
- "Project Score" and "Efficiency Score" fields to the Project Assessment.
- "Common Questions" section.
- "Implementation" section with Software and Hardware examples.
- "Abbreviations" section.
- "Operating Logic" section detailing "Project Score" and "Efficiency Score" formulas.
- "Responsibility Model" matrix for attribute ownership.
- "Calculated over Subjective" principle to Core Philosophy.
- "The CORE Integrity Check" section with expanded logic.

### Changed
- Refined "Why CORE?" section with a comparative approach table.
- Updated "vs. The Alternatives" table comparisons and removed ICE.
- Consolidated "Assessment Pillars" and "Archetype Assignment" into "Responsibility Model".
- Expanded acronyms (CSV, MD, CFO, FTE) throughout the documentation.
- Clarified "abstract complexity points" in Core Philosophy.
- Overhauled `CONTRIBUTING.md` with strict documentation standards ("Power of Three", "Structural Blueprint", "Visual Identity").
- Updated `LICENSE` to include the correct copyright year.

### Removed
- "ICE" from the alternatives comparison.
- "The Duration Integrity Check" (replaced by consolidated CORE Integrity Check).

## [0.1.0] - 2025-12-28

### Added
- Initial release of "The CORE Method".
- Comprehensive README explaining the CORE framework.
- "vs. The Alternatives" section comparing CORE to RICE, MoSCoW, ICE, and WSJF.
- "Owner" field (Full Name) to the Project Assessment identity table.
- "Archetype Assignment" guidelines to RECOMMENDED strategies.
- Contribution guidelines.

### Changed
- Consolidated "CORE Framework" and "Assessment Pillars" into a single, unified table.
- Consolidated "Project Assessment" data structure into a single unified table.
- Standardized data structure tables with a unified "Comments" column.
- Reordered "Assessment Pillars" in README to match the CORE acronym (Confidence, Outcome, Return, Effort).
- Updated "Conclusion" field definition to include a brief reasoning summary.

[Unreleased]: https://github.com/oktoeight-com/oktoeight-core-method/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/oktoeight-com/oktoeight-core-method/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/oktoeight-com/oktoeight-core-method/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/oktoeight-com/oktoeight-core-method/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/oktoeight-com/oktoeight-core-method/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/oktoeight-com/oktoeight-core-method/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/oktoeight-com/oktoeight-core-method/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/oktoeight-com/oktoeight-core-method/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/oktoeight-com/oktoeight-core-method/releases/tag/v0.1.0
