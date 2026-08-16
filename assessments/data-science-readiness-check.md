# Data Science Readiness — Evidence of Completion & RStudio Readiness Check

**Canvas assignment:** low-stakes, completion-based · Due 9/23/26 (Module 03, Week 7)

## Purpose

This activity helps determine what preparation or technical support you may need for the data-science portions of CUSW 415.

- This is **not** a test of whether you belong in this course.
- It is **not weighted** in your course grade.
- **Prior equivalent learning may count** — you should not repeat learning you've already done just to earn a particular provider's certificate.
- **Faculty determines equivalence** when a readiness area isn't a clean match to the default resource.
- **CWISE coaching does not substitute for demonstrating readiness** — you still complete Parts A and B yourself.

## Grading

**0% — completion-based, non-weight-bearing.** This activity is not part of any existing grading category and does not create a new one; see `syllabus.md` for the course's actual grading structure. It is submitted in good faith with all sections addressed.

## Before You Start — A Note on Privacy

**Submit only the minimum evidence needed.** If you're using prior-course documentation, redact anything not relevant to this readiness area. Do **not** upload:

- full transcripts containing unrelated/unnecessary information
- other students' information
- passwords or credentials
- restricted data or client information

---

## Part A — Data Science Readiness Evidence

For each area below, select the status that fits, and follow the instructions for that status. If a link is available it's included; where one isn't yet available, the provider/course is named without a hyperlink — that's a placement detail your instructor is still confirming, not something for you to search for on your own.

**Default provider:** Cognitive Class

**Your options for each area:**

- **A.** I completed the default readiness resource.
- **B.** I have prior learning that I believe addresses this readiness area.
- **C.** I have not completed this area and would like refresher/support guidance.

*If A:* briefly note when/how you completed it — a sentence is enough.
*If B:* provide (1) provider/course/resource name, (2) approximate completion date if known, (3) one or two sentences on how it addresses this readiness area, (4) minimal supporting evidence — a completion record, certificate, or a redacted excerpt of prior-course documentation. **Never an unredacted transcript.** Your instructor makes the equivalence determination; you don't need to argue the case exhaustively, just give enough to review.
*If C:* no evidence needed — just note that you'd like support. This is a normal, expected answer, not a problem to hide.

### Area 1 — Data Science 101 (Cognitive Class)

- [ ] A · [ ] B · [ ] C

> *(your response here)*

### Area 2 — Data Science Methodology (Cognitive Class)

- [ ] A · [ ] B · [ ] C

> *(your response here)*

### Area 3 — Data Visualization with R (Cognitive Class)

- [ ] A · [ ] B · [ ] C

> *(your response here)*

### Area 4 — Data Science with R (Cognitive Class)

[cognitiveclass.ai/learn/data-science-r](https://cognitiveclass.ai/learn/data-science-r)

- [ ] A · [ ] B · [ ] C

> *(your response here)*

---

## Part B — R Environment Readiness Check

### Your environment

- [ ] I'm using **RStudio / Posit Cloud** — the course default. See the [R & RStudio Reference Guide](../resources/r-rstudio-reference-guide.html) and [Posit's own beginner guide](https://education.rstudio.com/learn/beginner/) if you need a refresher.
- [ ] I'm using **Visual Studio Code with an instructor-approved R setup** — an approved alternative. If you're already using VS Code for R work, you can continue with it rather than installing a second IDE just for this course.

*You only need one working environment for this check — please don't install both.*

### Walk through the following and check off each as you complete it

1. [ ] I can access my R environment (RStudio/Posit Cloud, or my approved VS Code R setup).
2. [ ] I can open or create an R script.
3. [ ] I can tell the difference between the script (where code is written) and the console/terminal (where code runs and output appears).
4. [ ] I can create or open a project/workspace.
5. [ ] I can run a line of code from my script (not just typed directly into the console).
6. [ ] I can add a comment to my script (a line R ignores, usually starting with `#`).
7. [ ] I can load a package (e.g., `library(tidyverse)`).
8. [ ] I can locate files/resources within my project.
9. [ ] I can create and save a tiny practice CSV, then import it. Starter code — practice data only, synthetic, no real child or case records:

   ```r
   practice_data <- data.frame(
     placement_setting = c("Kinship Care", "Foster Family Home", "Group Home"),
     n_children = c(12, 27, 5)
   )
   write.csv(practice_data, "practice_data.csv", row.names = FALSE)

   my_import <- read.csv("practice_data.csv")
   ```

10. [ ] I can inspect the object I imported (e.g., `View(my_import)`, or clicking it in the Environment pane).
11. [ ] I can check its basic structure (e.g., `str(my_import)` or `names(my_import)`) and see the variable names.
12. [ ] I can verify the import worked — row/column count and variable names match what I expect.

**The habit to build:** never assume code did what you intended just because it ran without an error. Use **Import → Inspect → Verify** every time — after importing anything, actually look at it before you trust it.

**Brief verification note:** in a sentence or two, what did you check to confirm your import worked (row/column count, variable names, a sample value — anything concrete)?

> *(your response here)*

---

## How CWISE Can Help

CWISE — your instructor-approved AI tutor and coach — can support you with this check by:

- helping you understand the instructions
- helping you figure out what evidence you already have
- troubleshooting RStudio (or your approved VS Code R setup)
- explaining the difference between a script and the console/terminal
- helping you load a package
- helping you interpret an error message
- helping you verify that an import worked

When you ask for technical help, tell CWISE which environment you're using — for example: *"I am using RStudio..."* or *"I am using Visual Studio Code for R..."*

**CWISE coaching does not equal readiness completion.** Getting help from CWISE is fine and encouraged — but you still demonstrate the capability yourself in this check.

---

## Part C — Readiness Routing / Next Step

Based on Parts A and B, select the option that best describes where you are:

- [ ] **READY** — I have the minimum technical preparation for the next data-science steps in this course.
- [ ] **NEEDS REFRESHER** — I can proceed, but I'd benefit from some targeted review or support along the way.
- [ ] **NEEDS SETUP SUPPORT** — I need help getting my environment or resources working before I can move on to the next technical steps.

*This is not a pass/fail grade, and it isn't a judgment on whether you belong in this course. It tells your instructor and CWISE what kind of support to offer you.*

---

## Looking Ahead

Completing this check now means later Data Science Activities can focus on child-welfare content and analysis instead of first-time technical troubleshooting. If you selected NEEDS REFRESHER or NEEDS SETUP SUPPORT, that's exactly what this check is for — reach out so support can be lined up before you need it.
