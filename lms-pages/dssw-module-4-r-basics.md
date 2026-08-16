# DSSWE Module 4 — R Basics for Data Science

**Placement:** Week 13, Tuesday 10/28/26 (asynchronous)
**Treatment:** 0% — completion-based, non-weight-bearing practice. Not part of any existing grading category and does not create a new one; see `syllabus.md` for the course's actual grading structure.
**Estimated time:** 30–40 minutes, after completing the Data Science Readiness Check.

## Why This Matters

You've already confirmed your R environment works (Data Science Readiness Check, Module 03). This lesson is where that setup turns into actual practice: importing a real dataset, looking at what's in it, and learning one habit that will save you from a very common mistake — treating a category as if it were a number.

## Before You Start

Download **[GCBS Practice Dataset v2.1](../resources/GCBS_Practice_Dataset_v2_1_Student.xlsx)**. This is a **synthetic social-work case-management dataset** — simulated client cases, case managers, and service data, built for data-science practice. It is not foster-care placement data, and it does not represent real CAU students, clients, agencies, or Georgia populations. You'll work with real (restricted-use) child welfare data later, in Module 09's capstone; this dataset exists so you can practice R skills safely first.

## The Four Questions to Ask Every Time

Before you trust any result from R, ask yourself:

1. **What am I asking R/software to do?**
2. **What does this variable/data represent?**
3. **How do I know the code/procedure did what I intended?**
4. **What can I responsibly say/do with the result?**

You'll come back to these at every verification step below.

**The core rule:** never assume code did what you intended just because it ran without an error. A script can run cleanly and still produce the wrong answer. Verification isn't an optional last step — it's built into every step below.

---

## Engage: Getting Oriented

If you need a refresher on any of this, the [R & RStudio Reference Guide](../resources/r-rstudio-reference-guide.html) covers all of it in more depth — this lesson links back to specific sections rather than repeating them.

- **Script vs. console:** you write code in a script (saved, reusable); you run it and see output in the console.
- **Project/workspace:** open or create an RStudio/Posit project for this activity, so file paths behave predictably. See [Working Directory & Projects](../resources/r-rstudio-reference-guide.html#directory).
- **Comments:** a line starting with `#` — R ignores it, but it's useful for you and anyone reading your script later.
- **Objects and assignment:** `my_data <- something` stores `something` under the name `my_data`. The `<-` is the assignment operator.
- **Packages — install vs. load:** `install.packages("tidyverse")` downloads a package (once, ever). `library(tidyverse)` loads it into your current session (every time you start a new session). If you completed the Readiness Check, you've already done this once.

```r
# Load the two packages this lesson uses
library(tidyverse)
library(readxl)
```

---

## Execute: Import → Inspect

### Step 1 — Import

Place `GCBS_Practice_Dataset_v2_1_Student.xlsx` in your project folder, then:

```r
research_data <- read_excel("GCBS_Practice_Dataset_v2_1_Student.xlsx", sheet = "Research_I_Data")
```

We're using the **Research_I_Data** sheet — it's the smaller, simpler of the two research sheets in this workbook, which makes it a better starting point than jumping straight into the full case dataset.

### Step 2 — Inspect and Verify

```r
names(research_data)   # what columns exist?
str(research_data)     # what type is each column?
summary(research_data) # quick numeric overview
```

**Verify before moving on:**

- **Rows:** you should see **300**.
- **Columns:** you should see **26**.
- **Key identifier:** `case_id` values should look like `CASE0001`, `CASE0002`, etc. — structurally plausible synthetic IDs, not real names or Social Security numbers (there are none in this dataset).

If your numbers don't match, stop and check your `read_excel()` call before doing anything else — a wrong sheet name or a partial download is the most common cause, and it's much easier to fix now than after you've built on top of it.

*(Question 3 from above, applied: how do I know the import worked? Row count, column count, and a plausible-looking `case_id` — checked directly, not assumed.)*

---

## Domain Check: What Does This Data Represent?

Open the **Codebook** sheet in the same workbook. For any column you're not sure about, look it up there before assuming you know what it means. A few you'll use in this lesson:

- `has_disability` — "Binary indicator of one or more reported disabilities." Integer type.
- `has_health_insurance` — "Binary insurance coverage indicator." Integer type.
- `mental_health_score_baseline` — "Baseline need score, 0–100; higher indicates greater need."

*(Question 2 from above: what does this variable represent? Not "what does it look like" — what does the Codebook actually say it means?)*

---

## The Core Idea: A Number Isn't Always a Quantity

> **A computer may store a category as a number, but that does not mean the number is a quantity.**

Try this:

```r
mean(research_data$has_disability)
```

R will happily give you a number — something like `0.14`. **That number is meaningless as stated.** `has_disability` isn't a quantity you can average; it's a *category* (No/Yes) that happens to be stored as `0`/`1`. R doesn't know that — it just sees numbers and computes. You're the one who has to know the difference.

### Convert → Inspect → Verify

Open the **Value_Labels** sheet. Find the rows for `has_disability` — you'll see `0 = No` and `1 = Yes`.

```r
research_data <- research_data |>
  mutate(has_disability_label = factor(has_disability,
                                        levels = c(0, 1),
                                        labels = c("No", "Yes")))

count(research_data, has_disability_label)
```

**Verify:**

- Look at the **levels** — do you see exactly "No" and "Yes"? (Not "0" and "1" — if you do, the conversion didn't work as intended.)
- Do the two counts **add up to 300** — the total number of cases?
- Compare `research_data$has_disability` (the original numbers) against `research_data$has_disability_label` (the new factor) for a few rows — do they match what Value_Labels says they should?

*(Question 3 again: how do I know the conversion worked? Levels look right, counts sum to the expected total, and a spot-check against the original column matches.)*

**What this is not:** this is not "recoding" in the sense of changing what the data means — you're translating a storage code into its documented label, using the codebook the dataset itself provides. And it's not `as.numeric(factor(...))` either — turning a factor back into a number to "recover" the category is not a valid technique; if you need the original code, the original column is still right there.

---

## Reinforcement Pass

Now do the same four-step habit — **Convert → Inspect → Count → Verify** — on a second variable: `has_health_insurance` (also 0/1, also documented in Value_Labels). This time, write the code yourself before checking the steps above. You have a working example to adapt, but try to write the `mutate()` and `count()` lines from memory first.

*(A note on scope: `cognitive_difficulty` is a similar variable, but it only exists in `Research_II_Data`, not `Research_I_Data` — the sheet this lesson uses. Since this lesson works from a single import, `has_health_insurance` is the variable actually available to reinforce with here.)*

---

## Explore: One More Look

Try `filter()` and `select()` on `research_data` — for example, look at only the columns you care about for cases where `has_disability_label == "Yes"`:

```r
research_data |>
  filter(has_disability_label == "Yes") |>
  select(case_id, service_area, has_disability_label, mental_health_score_baseline)
```

`arrange()` is worth trying too, if you want to sort that result by `mental_health_score_baseline`. You don't need to master these — just get a feel for how they chain together with the pipe (`|>`).

---

## A Note on Missing Values

You may notice some values that look unusual as you explore. **Missing-value codes require codebook/domain knowledge to handle correctly** — a value that looks wrong might be intentional, might mean something specific, or might genuinely be missing. **Do not convert anything to `NA` on your own guess about what it means.** This lesson introduces the idea; you'll get hands-on practice identifying and handling messy/missing data with the `Dirty_Data_Student` sheet in a later module.

---

## Three-Language Bridge

| Research language | R language | Interpretation language |
|---|---|---|
| "What share of clients in this sample have a reported disability?" | `count(research_data, has_disability_label)` | "X% of this **synthetic sample** reported a disability — a proportion describing this practice dataset, not a claim about any real population." |

Keep your interpretation limited to *this synthetic sample* — GCBS is practice data, not a survey of any real group of people.

---

## What Can I Responsibly Say?

*(Question 4, one more time.)* From this lesson, you can responsibly say things like "in this synthetic practice dataset, X out of 300 cases were coded as having a reported disability." You cannot responsibly say anything about real disability rates, real clients, or any real population — this is practice data, built for learning R, not for drawing real-world conclusions.

---

## How CWISE Can Help

CWISE can help you with this lesson by:

- explaining the difference between script and console
- helping you figure out where a file needs to live for `read_excel()` to find it
- troubleshooting a package error
- helping you interpret an R error message
- explaining `dplyr` syntax (`mutate()`, `filter()`, `count()`, etc.)
- talking through what a labelled variable is and why conversion matters
- helping you think through a verification question

When you ask for help, tell CWISE which environment you're using — for example: *"I am using RStudio..."* or *"I am using Visual Studio Code for R..."*

**CWISE does not replace:** running the code yourself, checking the actual output, interpreting what the variable means, or explaining your result in your own words. Those are yours to do.

---

## Mastery Check — What to Submit

Keep this concise. For each item, a sentence or two is enough:

1. **What you imported** — dataset/sheet name, and your row/column verification (300 / 26).
2. **The variable you converted** (`has_disability`) — what the numeric codes mean, according to Value_Labels.
3. **Your converted factor's levels and category counts** — do they sum to 300?
4. **Your reinforcement variable** (`has_health_insurance`) — same information.
5. **One explanation, in your own words:** why is it wrong to treat `has_disability` as a quantity (e.g., to average it)?

## Looking Ahead

This lesson previews exactly what Module 07's Hands-On Data Wrangling builds on — you'll use `filter()`, `select()`, `mutate()`, `group_by()`, and `summarize()` at real scale there, on the same kind of practice data, before moving to actual child welfare data for the Module 09 capstone.
