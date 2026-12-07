# Project Plan — Aetherion Technology Informational Website

**Project Manager:** Benjamin Duske
**Course:** CMPA 3301, Texas Tech University
**Deadline:** Wednesday, December 9, 2026, 11:59 PM CT
**Related documents:** [Scope statement](scope.md) · [Retrospective](retrospective.md)

This plan follows PMUPM Chapter 4. It contains a TAME risk analysis and a task schedule (Work Breakdown Structure) built from the scope baseline.

## 1. Risk Analysis (TAME)

Each risk is scored with the course formula: **Actual Risk = Impact × Probability**, with both rated 1 (low) to 5 (high), so the maximum is 25. Responses use the TAME strategies: **T**ransfer, **A**ccept, **M**itigate, **E**liminate.

| # | Risk | Impact | Probability | Score | Strategy | Response |
|---|---|:---:|:---:|:---:|---|---|
| R1 | Time conflict between a full-time job, other coursework, and the Dec 9 deadline | 4 | 4 | 16 | Mitigate | Work in fixed milestones, build required deliverables first, and cut optional polish if a milestone slips. |
| R2 | Scope creep from extra feature or content ideas | 4 | 3 | 12 | Mitigate | Hold the two-page baseline and evaluate any change against time, quality, and budget before accepting it. |
| R3 | Confidential, proprietary, or personal information appears in a public repository | 5 | 2 | 10 | Eliminate | Keep content high-level and informational. Put no keys, credentials, internal project details, or personal contact information in any file. Scan every commit before pushing. |
| R4 | Broken links, wrong relative paths, or a failed GitHub Pages deployment | 4 | 2 | 8 | Mitigate | Use relative links only, publish early, and test the live site in a private window. |
| R5 | Content overstates what Aetherion Technology offers | 3 | 2 | 6 | Eliminate | State clearly that the site is informational. Describe interests and approach, not product capabilities. |
| R6 | Peer feedback arrives late | 2 | 3 | 6 | Accept | Continue from the documented baseline and revise the scope when feedback arrives. |
| R7 | GitHub service outage near the deadline | 3 | 1 | 3 | Transfer | Hosting and version control are provided by GitHub. Keep a complete local copy as a fallback. |

**Highest priority:** R1 (16) and R2 (12) receive the most attention. R3 has the greatest impact and is eliminated by design.

## 2. Task Schedule (Work Breakdown Structure)

| ID | Task | Deliverable | Target date | Est. effort |
|---|---|---|---|---:|
| 1 | **Define the project** | | | |
| 1.1 | Write the initial scope statement | `docs/scope.md` v1.0 | Nov 25 | 1 hr |
| 1.2 | Exchange peer review | Feedback received | Dec 3–6 | 1 hr |
| 2 | **Plan the project** | | | |
| 2.1 | Revise the scope with peer feedback | `docs/scope.md` v2.0 | Dec 7 | 1 hr |
| 2.2 | Write risk analysis and WBS | `docs/plan.md` | Dec 7 | 1 hr |
| 3 | **Build the website** | | | |
| 3.1 | Create semantic HTML structure for both pages | `index.html`, `about.html` | Dec 7 | 1.5 hr |
| 3.2 | Write the shared responsive stylesheet | `style.css` | Dec 7 | 1.5 hr |
| 3.3 | Write clear, accurate page content | Page copy | Dec 7 | 1 hr |
| 4 | **Publish and test** | | | |
| 4.1 | Create public repository and push commits | GitHub repository | Dec 7 | 0.5 hr |
| 4.2 | Enable GitHub Pages | Live website | Dec 7 | 0.5 hr |
| 4.3 | Test navigation, links, and layouts at 375, 768, and 1440 px | Test results | Dec 8 | 1 hr |
| 5 | **Close the project** | | | |
| 5.1 | Write README with purpose and links | `README.md` | Dec 7 | 0.5 hr |
| 5.2 | Write the retrospective | `docs/retrospective.md` | Dec 8 | 1 hr |
| 5.3 | Final check against the rubric and submit the repository link | Canvas submission | Dec 9 (before 11:59 PM CT) | 0.5 hr |

**Total estimated effort:** about 11.5 hours, within the 10–12 hour target in the scope.

## 3. Accountability Cadence

At the end of each work session I review what was committed, name any obstacle, and set the next task. Any approved change is recorded in this plan and in `scope.md` and committed to Git.

## Reference

Kogon, K., Blakemore, S., & Wood, J. (2024). *Project management for the unofficial project manager* (Updated and rev. ed.). BenBella Books.
