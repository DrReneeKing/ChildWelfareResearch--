# M03 — Disparities & Group Comparisons

*Controlled Child Welfare pilot fixture (CUSW 415) — not the full nine-module course.*

## WHY THIS MATTERS

Child welfare research and practice regularly compare outcomes across racial and ethnic groups to
identify **disparities** — differences in outcomes between groups. Finding a difference is a
descriptive fact. Explaining *why* the difference exists is a separate, much harder question, and
one that a simple group comparison cannot answer by itself. This module teaches you to produce a
group comparison correctly and to talk about it responsibly.

## TECHNICAL SKILL

By the end of this module you will be able to:

- Group simulated cases by a categorical variable with `group_by()`.
- Produce a group-level descriptive summary with `summarise()`.
- Build a simple `ggplot2` visualization of a group comparison.
- Verify that your grouped summary is consistent with the underlying data.

## DOMAIN KNOWLEDGE

`race_ethnicity` and `placement_type` (and other pilot variables) can be compared across groups to
describe patterns in this simulated dataset. In real child welfare research, observed disparities
are understood within **structural context** — policy, resources, historical inequity, service
availability — not as evidence about the groups themselves. This module deliberately avoids
**deficit framing**: a disparity is a signal to investigate structural and systemic causes, not a
statement about any group's behavior or worth.

## PLAIN LANGUAGE

A **disparity** is an observed difference between groups. **Causation** means one thing produced
another. Finding a disparity never by itself proves a cause. You need a research design built to
test causation (which this simulated dataset is not) before you can make a causal claim.

## ENGAGE

If two groups in a dataset show different average outcomes, what are at least two very different
possible explanations — one structural/contextual, one about measurement or data quality — before
you would ever consider a causal one?

## EXECUTE

```r
library(dplyr)
library(ggplot2)

cw <- read.csv("data/child-welfare-pilot/child_welfare_pilot_clean.csv",
                stringsAsFactors = FALSE)
```

**Step 1 — Group and summarize.**

```r
group_summary <- cw %>%
  group_by(race_ethnicity) %>%
  summarise(
    n                    = n(),
    mean_placement_count = round(mean(placement_count), 2),
    .groups = "drop"
  )

group_summary
```

**Step 2 — Visualize the comparison.**

```r
ggplot(group_summary, aes(x = race_ethnicity, y = mean_placement_count)) +
  geom_col() +
  coord_flip() +
  labs(
    title = "Mean placement_count by race_ethnicity (SIM-CW-001, simulated)",
    x = "race_ethnicity",
    y = "mean placement_count"
  )
```

Let the plot display in your R session — do not save it to a file for this exercise.

## EVALUATE

Does every group's `n` add up to the full sample size you found in M01/M02? Is any group's `n` so
small that a mean computed from it should be treated cautiously (a mean of 3–4 cases is far less
stable than a mean of 80+ cases)? Note that explicitly before interpreting the comparison.

## EXPLORE

Try grouping by `placement_type` instead of `race_ethnicity`, or try a second outcome variable
(e.g., `length_of_stay_days`) with the same `group_by()` + `summarise()` pattern. The workflow
transfers directly — only the variables change.

## DOMAIN CHECK

If your grouped summary shows one group with a higher mean `placement_count` than another, list
at least three possible structural or contextual explanations (e.g., differences in available
kinship placements, differences in service access, historical policy patterns, or simply small
group size producing an unstable mean) before ever considering an explanation about the group
itself. This list-first habit is the core disparity-vs-causation discipline this module teaches.

## VERIFY

1. **What am I asking R/software to do?** — group simulated cases by `race_ethnicity` and compute
   each group's mean `placement_count`, then visualize the comparison.
2. **What does the variable/data represent?** — a simulated race/ethnicity category and a
   simulated placement-count outcome for each case.
3. **How do I know the code/procedure did what I intended?** — the group `n` values sum to the
   full sample, and spot-checking one group's raw rows against its reported mean is consistent.
4. **What can I responsibly say/do with the result?** — you can describe an observed difference
   *in this simulated dataset*. You cannot claim the difference reflects a real population, and you
   cannot claim any group characteristic *caused* the difference.

**Never assume code did what you intended simply because it ran without an error.** A `group_by()`
+ `summarise()` pipeline that runs cleanly can still be summarizing the wrong grouping variable —
checking that the group `n` values sum correctly is what catches that.

## WATCH FOR

- **A difference between groups in simulated descriptive data is not proof that group membership
  caused the difference.** Say this explicitly whenever you report a group comparison.
- Small-`n` groups produce unstable means — flag them rather than treating every group's mean as
  equally reliable.
- Avoid deficit framing: do not phrase a disparity as if it reflects something about a group's
  behavior, culture, or worth. Frame it as a pattern that invites structural investigation.
- Do not save the plot to a file — display it in the session only, consistent with this exercise's
  scope.

## CONNECT ACROSS TOOLS

`group_by()` + `summarise()` in R is the same underlying operation as a pivot table's "group by
row field, aggregate a value field" in a spreadsheet, or a `GROUP BY` clause in SQL. The
disparity-vs-causation caution applies identically no matter which tool produced the group
comparison — the tool never supplies the causal explanation; only a designed study can.

## TECHNICAL PRACTICE

Using `child_welfare_pilot_clean.csv`:

1. Produce a `group_by(race_ethnicity)` + `summarise()` table reporting `n` and mean
   `placement_count` for each group.
2. Verify that the group `n` values sum to the full dataset's row count.
3. Build the `ggplot2` bar comparison shown above (or an equivalent visualization) and let it
   display in your session.
4. Identify any group whose `n` is small enough to interpret its mean cautiously.

## KNOWLEDGE + APPLICATION PRACTICE

In your own words (2–4 sentences), answer:

- Using **"In this simulated dataset…,"** describe the group comparison you produced (which
  group(s) had higher/lower mean `placement_count`), including a caution about any small-`n`
  group.
- List two structural or contextual explanations you would investigate before considering any
  causal explanation for the pattern you observed.

## MASTERY CHECK

You have met this module's goal when you can, using `child_welfare_pilot_clean.csv`:

- Produce a verified `group_by()` + `summarise()` comparison and a corresponding simple `ggplot2`
  visualization.
- Correctly identify any small-`n` group and interpret its mean cautiously.
- State, without hedging, that an observed group difference is not proof of causation.
- Offer at least two structural/contextual explanations for an observed disparity, without using
  deficit framing.

---
*Data source: SIM-CW-001 (wholly simulated). See `child_welfare_pilot_codebook.md` and
`child_welfare_pilot_data_dictionary.csv` for the full variable list.*
