# Project Retrospective — Aetherion Technology Informational Website

**Project Manager:** Benjamin Duske
**Course:** CMPA 3301, Texas Tech University
**Related documents:** [Scope statement](scope.md) · [Project plan](plan.md)

This retrospective follows PMUPM Chapter 7 and the three questions from the course. It is blameless: the goal is to understand why things happened and improve the process, not to assign fault (Kogon et al., 2024).

## Outcome

The project delivered what the scope defined: a public repository, a live two-page website on GitHub Pages, and the three planning documents. I tested the live site at 375 px, 768 px, and 1440 px widths. Navigation links and the shared stylesheet worked on both pages, and no layout showed horizontal scrolling. Every required file exists, and the commit history records the work in steps.

## What went well

- **Planning before building.** Writing the scope first, then the plan, then the code kept the build small and focused. When I had to decide what to put on the pages, the scope's exclusions answered most questions quickly.
- **Peer feedback improved the scope.** Two reviewers pointed out two gaps: the milestone schedule used week labels instead of dates, and the terms "human-centered" and "agentic systems" were unexplained. I fixed both in version 2.0 of the scope and added plain-language definitions to the About page. Both changes made the project clearer.
- **Reusing a proven workflow.** Project 02 taught me the full cycle of public repository, small commits, GitHub Pages, and testing in a private window. This time the repository went live without rework.
- **Protecting information on purpose.** Because the repository is public, I treated risk R3 (unintended disclosure) as the highest-impact risk. I kept the content high-level and scanned every file for emails, keys, and personal details before the first push.
- **Accessibility from the start.** A skip link, semantic landmarks, visible focus styles, and link colors with strong contrast were part of the first version and not a late fix.

## What went wrong

- **A compressed build window.** Peer feedback arrived on December 3 and 6, so I could not finalize the scope until then. The website and plan were built on December 7 for a December 9 deadline. The schedule held, but I had almost no spare time. This was risk R1, and it was the main pressure on the project.
- **Conflicting dates and instructions across sources.** Several course materials carried dates from an earlier term, the Assignment 04 schedule was corrected mid-term, and the Project 03 instructions file was replaced on the morning of December 7. I spent time confirming which version applied instead of working on the content.
- **Deployment delay.** GitHub Pages returned a 404 for several minutes after I enabled it, even though the files were correct. I had expected this, but it showed that publishing needs a time buffer.
- **A past lesson that I applied.** On Project 02, GitHub rejected my first push because my commits used a private email address. For this project I set my GitHub noreply address before the first commit, so the issue did not recur.

## What I would do differently next time

1. **Build in parallel with the review period.** I would begin the site structure as soon as the scope baseline exists. Peer feedback would then change content, not start the build.
2. **Create a requirements checklist on day one.** I would write the rubric items into a checklist when I receive the assignment, and confirm which version of the instructions is current once, at the start. This addresses the conflicting-source problem.
3. **Hold a midpoint retrospective.** Epstein (2019) suggests comparing yourself to yourself and planning experiments (p. 255). A short check halfway through, using the same three questions, would catch the schedule pressure earlier.
4. **Publish a skeleton first.** I would put a minimal page live on day one, so the deployment delay and any path problems appear while there is still time to fix them.

## Reflection

This course asked me to treat documentation as part of the work. The most useful habit I am keeping is simple: define what "done" looks like before starting, and write down what I will not do. That habit matches my professional work, where a clear scope is what keeps a system dependable.

## References

Epstein, D. (2019). *Range: Why generalists triumph in a specialized world*. Riverhead Books.

Kogon, K., Blakemore, S., & Wood, J. (2024). *Project management for the unofficial project manager* (Updated and rev. ed.). BenBella Books.
