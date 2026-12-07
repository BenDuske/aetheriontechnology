# Final Project Scope Statement — Aetherion Technology Informational Website

**Project:** Aetherion Technology — Informational Website
**Project Manager:** Benjamin Duske
**Course:** CMPA 3301, Texas Tech University
**Version:** 2.0 — Revised after peer feedback
**Related documents:** [Project plan](plan.md) · [Retrospective](retrospective.md)

## 1. Project Purpose and Justification

The purpose of this project is to develop a professional, accessible, two-page informational website introducing Aetherion Technology and its focus on human-centered artificial intelligence. The website gives prospective visitors a clear explanation of the organization's mission, areas of technological interest, and approach to responsible AI development. The project addresses the need for a concise online introduction without the complexity of a full commercial platform.

## 2. Project Objectives

- Design, develop, test, and publish a functional two-page static website using HTML and CSS before the final project deadline.
- Communicate the organization's mission and research interests in clear, accurate language appropriate for a general audience.
- Define the terms "human-centered" and "agentic systems" in plain language so that visitors unfamiliar with them can follow the site.
- Maintain a consistent visual identity, intuitive navigation, and responsive layout across both pages.
- Demonstrate project management practices through documented scope, risk analysis, scheduling, version control, and retrospective evaluation.

## 3. Stakeholders and Responsibilities

| Stakeholder | Responsibility or expectation |
|---|---|
| Benjamin Duske, project manager and developer | Own scope, schedule, design, implementation, testing, documentation, and submission. |
| Course instructor, academic stakeholder | Evaluate deliverables against course requirements and provide feedback. |
| Classmates, peer reviewers | Provided constructive feedback on the scope statement on December 3 and 6, 2026. |
| Prospective website visitors, intended audience | Access understandable information and navigate the site without unnecessary complexity. |

## 4. Deliverables and In-Scope Work

### Website

- `index.html`: Homepage containing the organization name, a concise mission statement, an overview of its AI focus, and navigation to the About page.
- `about.html`: About page describing the organization's purpose, its human-centered design principles, and three focus areas: responsible AI, agentic systems, and emerging computing technologies. It separates research interests from available products and states plainly that the site is informational.
- `style.css`: Shared external stylesheet defining typography, colors, spacing, navigation, and responsive layouts for both pages.
- Published website hosted through GitHub Pages, with both pages accessible through working relative navigation links.

### Plain-language definitions (added after peer feedback)

Visitors may not know the terminology, so `about.html` will define each term at a conceptual level:

- **Human-centered:** the needs of the person come first. The four principles named on the site are user control, privacy by default, clarity, and accessibility.
- **Agentic systems:** software that can plan and carry out several steps toward a goal a person sets, with a human kept in the loop for important decisions.

These definitions describe concepts only. They do not describe the capabilities of any specific system.

### Project documentation and repository

- `README.md`: Project purpose, repository overview, link to the live website, and link to the `docs/` directory.
- `docs/scope.md`: This revised project scope statement.
- `docs/plan.md`: TAME risk analysis (Transfer, Accept, Mitigate, Eliminate) and task schedule, following Chapter 4.
- `docs/retrospective.md`: Final reflection describing outcomes, lessons learned, challenges, and improvements, following Chapter 7.
- Git commit history documenting meaningful development milestones with descriptive commit messages.

### Planned repository structure

```text
aetheriontechnology/
├── README.md
├── index.html
├── about.html
├── style.css
└── docs/
    ├── scope.md
    ├── plan.md
    └── retrospective.md
```

## 5. Out of Scope

The project will not include e-commerce, payment processing, authentication, databases, server-side applications, live AI agents, API integrations, contact forms requiring a backend, JavaScript, paid hosting, custom domains, or additional website pages. It will not serve as a production-ready corporate platform. It will not describe the capabilities of any specific product or system, and it will not publish proprietary technical details, credentials, or personal contact information. Additional functionality requires formal scope review and approval.

## 6. Project Constraints

| Constraint | Baseline |
|---|---|
| Time | Target 10–12 hours of development and documentation; complete final testing and submission by the official Project 03 deadline (Wednesday, December 9, 2026, 11:59 PM CT). |
| Quality | Two functional pages, consistent design, readable content, responsive layout, working navigation, and complete project documentation. |
| Budget | $0 additional direct expenses; use existing computer, internet connection, editor, Git, and free GitHub Pages hosting. |
| Resources | One student responsible for all execution; peer and instructor feedback subject to availability. |

## 7. Assumptions and Dependencies

- Existing access to GitHub, a code editor, and a web browser remains available.
- A static informational website is appropriate for the final project topic and hosting requirements.
- GitHub Pages can publish the selected repository without additional hosting fees.
- Peer feedback was received on December 3 and 6, 2026, and is incorporated in this version where it improves the deliverable without jeopardizing the schedule.
- The final Week 08 assignment instructions were checked before implementation. Any additional mandatory requirements are incorporated through a documented scope revision.

## 8. Acceptance Criteria and Success Measures

The project is complete when:

- [ ] Both HTML pages load successfully on the published website and link to one another.
- [ ] Both pages use the same external stylesheet and consistent navigation, typography, and colors.
- [ ] Layouts are tested at approximately 375 px, 768 px, and 1440 px viewport widths without unintended horizontal scrolling.
- [ ] Semantic headings, keyboard-accessible navigation, visible focus indicators, and meaningful alternative text for any informative images are present.
- [ ] HTML and CSS are checked for errors, and internal links are verified manually.
- [ ] `about.html` defines "human-centered" and "agentic systems" in plain language.
- [ ] All required repository files exist and contain complete, relevant content.
- [ ] README links to the working live website and documentation folder.
- [ ] Meaningful Git commits document the development process.
- [ ] The final submission satisfies the official Project 03 instructions and deadline.

## 9. Milestones and Schedule

Dates were added after peer feedback asked for specific target dates in place of week labels.

| Milestone | Target dates | Estimated effort |
|---|---|---:|
| Submit initial scope statement | Nov 25 | 1 hour |
| Exchange peer reviews and receive feedback | Dec 3–6 | 1 hour |
| Revise scope, write risk analysis and schedule | Dec 7 | 2 hours |
| Develop page structure, content, and shared stylesheet | Dec 7 | 4 hours |
| Publish, then test responsiveness, accessibility, and navigation | Dec 7–8 | 2–3 hours |
| Complete retrospective and final submission | Dec 8–9 (before 11:59 PM CT) | 1–2 hours |

## 10. Initial Risks and Responses

The full analysis with scores is in [plan.md](plan.md).

| Risk | Response |
|---|---|
| Scope creep from additional feature ideas | Mitigate through a two-page baseline and formal change evaluation. |
| Competing academic or professional obligations | Mitigate by scheduling work in discrete milestones and prioritizing required deliverables. |
| Confidential or personal information in a public repository | Eliminate by keeping content high-level and scanning each commit. |
| Broken links or deployment issues | Mitigate through early publication and verification of relative paths. |
| Incomplete or inaccurate content | Eliminate overstated claims by keeping descriptions informational. |
| Delayed peer feedback | Accept the possibility and continue from the documented baseline. |

## 11. Scope Change Control and Accountability

Any proposed change will be documented with its intent, expected value, and impact on time, quality, and budget. I will distinguish scope discovery from scope creep by evaluating whether the change advances the project objectives without compromising required deliverables. Changes affecting academic requirements will be clarified with the instructor before implementation. Approved changes will be reflected in the scope and plan documents and committed to Git. At the end of each work session, I will review completed commitments, identify obstacles, and establish the next actionable task.

## 12. Revision History

| Version | Change |
|---|---|
| 1.0 | Initial scope baseline submitted for Assignments 03 and 04. |
| 2.0 | Revised after peer feedback. Added specific target dates to the milestone schedule (feedback from one reviewer). Added plain-language definitions of "human-centered" and "agentic systems" and a scope exclusion on describing specific capabilities (feedback from a second reviewer). Updated the repository structure and added a reference to the plan. |

## 13. Scope Approval

This document is the scope baseline for Project 03. I will use it to guide implementation and evaluate completion. Instructor approval is not represented as already obtained.

## Reference

Kogon, K., Blakemore, S., & Wood, J. (2024). *Project management for the unofficial project manager* (Updated and rev. ed.). BenBella Books.
