# M01 — Child Welfare Data & Placement Settings

*Controlled Child Welfare pilot fixture (CUSW 415) — not the full nine-module course.*

## WHY THIS MATTERS

Child welfare agencies record where a child lives while in care — a **placement setting**. That
setting is stored in data systems as a *code* (a number), not as a sentence. Before you can say
anything responsible about placement settings, you need to be able to import that data into R,
look at it honestly, and understand what each code actually represents. This module builds that
foundation using SIM-CW-001, a wholly **simulated** child welfare dataset built for this pilot —
no real case records are used anywhere in this course.

## TECHNICAL SKILL

By the end of this module you will be able to:

- Import an SPSS-format (`.sav`) dataset into R with `haven::read_sav()`.
- Inspect a labelled categorical variable and identify that it is stored as a number with
  attached labels.
- Convert a labelled variable into a readable factor with `haven::as_factor()`, while keeping the
  original coded variable.
- Verify that the conversion preserved the correct meaning.

## DOMAIN KNOWLEDGE

`placement_type` records where a child was placed: **1 = Kinship foster home, 2 = Nonrelative
foster home, 3 = Group home, 4 = Institution**. These are not ranked from "best" (1) to "worst"
(4) — they are *categories*, not a scale. Placement setting is one part of a child's care
experience; it interacts with placement stability (M02) and with patterns that differ across
groups (M03).

## PLAIN LANGUAGE

> A computer may store a category as a number, but that does not mean the number is a quantity.

`placement_type` is stored in the `.sav` file as the numbers 1–4. R will *let* you add, average,
or sort those numbers — but "the average placement type is 2.3" is meaningless. 1–4 are labels
wearing number costumes. Your job in this module is to unmask them correctly and verify you did
it right.

## ENGAGE

Before opening R: if a spreadsheet column just said `2` with no header, would you know what it
meant? Data systems solve this with **labels** attached to codes — you have to ask R to show you
those labels; it will not do it automatically.

## EXECUTE

Load the package and import the clean simulated dataset:

```r
library(haven)
library(dplyr)

cw <- read_sav("data/child-welfare-pilot/child_welfare_pilot_clean.sav")
```

**Step 1 — Inspect before you assume anything.**

```r
str(cw$placement_type)
class(cw$placement_type)
attributes(cw$placement_type)
```

Notice the class includes `haven_labelled`. That is your signal: this column *looks* numeric but
*means* something categorical. `attributes()` shows you the label map R read out of the `.sav`
file — this is where `1 = Kinship foster home`, etc. come from. You did not have to memorize the
codebook; the file carries its own labels.

**Step 2 — Convert, without losing the original.**

```r
cw <- cw %>%
  mutate(placement_type_label = as_factor(placement_type))
```

This keeps `placement_type` (the original coded column) *and* adds `placement_type_label` (the
readable factor). Preserving the source column means you can always go back and check your work
against the original code.

**Step 3 — Look at what you made.**

```r
levels(cw$placement_type_label)
count(cw, placement_type, placement_type_label)
```

## EVALUATE

Read the `count()` output. Does every numeric code map to exactly one label, and does that
mapping match the codebook (1 = Kinship foster home, 2 = Nonrelative foster home, 3 = Group home,
4 = Institution)? If a code is missing from your table, or a label looks wrong, stop — do not
continue to M02/M03 style summaries on a variable you have not verified.

## EXPLORE

Try `table(cw$placement_type_label)` instead of `count()`. Try inspecting a different labelled
variable in the same file, if one exists, using the same `str()` / `attributes()` pattern. The
inspection habit — not the specific function — is the transferable skill.

## DOMAIN CHECK

Ask yourself: does "Group home" or "Institution" sound like a *setting a child lives in*, or like
a *number on a scale*? If your R code ever produces something like "the mean placement type was
2.4," that is a sign the categorical meaning has been lost somewhere in your workflow — go back
and check whether you are operating on the coded column or the labelled factor, and whether either
one should be summarized with a mean at all.

## VERIFY

Ask, and answer in writing, the four verification questions:

1. **What am I asking R/software to do?** — e.g., "convert the coded `placement_type` column into
   a readable factor without losing the original values."
2. **What does the variable/data represent?** — a child's placement setting at a point in the
   simulated case record, one of four categories.
3. **How do I know the code/procedure did what I intended?** — the `count()` table shows every
   code mapped to exactly one label, matching the codebook, and the original `placement_type`
   column is still present and unchanged.
4. **What can I responsibly say/do with the result?** — you can describe *how many* simulated
   cases fall in each placement-setting category. You cannot say one code is "more" or "less"
   than another, and you cannot generalize this simulated distribution to any real population.

**Never assume code did what you intended simply because it ran without an error.** `as_factor()`
running without a warning does not by itself prove the labels are correct — the `count()` check
does.

## WATCH FOR

- **A factor is not the same thing as a character string**, and neither is automatically the same
  thing as the original numeric code. Keep track of which version of a variable you are using.
- **Converting is not recoding.** `as_factor()` applies the labels the file already carries; it
  does not let you invent new categories or collapse existing ones without a separate, deliberate
  decision.
- **Do not convert every labelled variable "just in case."** Convert the variable you are actually
  using, and check it.
- **`as.numeric()` on a factor is a trap.** `as.numeric(cw$placement_type_label)` returns the
  factor's *internal* level numbers — which may or may not match the original source codes,
  depending on how the factor's levels ended up ordered. If you ever need the original numeric
  code back, use the original `placement_type` column, not `as.numeric()` on the factor.
- A missing/blank placement-setting value in real data systems would need domain follow-up before
  being dropped; in this simulated file, check for any unexpected `NA` before summarizing.

## CONNECT ACROSS TOOLS

If you have used SPSS directly, "value labels" is the same underlying concept `haven` is exposing
to R — R is not inventing new metadata, it is reading the labels that were already stored in the
`.sav` file. If you go on to use `child_welfare_pilot_clean.csv` instead of the `.sav` file, note
that a CSV cannot store value labels the same way — you would need the codebook
(`child_welfare_pilot_codebook.md`) to know what each code means, since the CSV import will simply
give you a plain integer column with no attached labels.

## TECHNICAL PRACTICE

Using `child_welfare_pilot_clean.sav`:

1. Import the file and confirm `nrow()` matches the expected simulated sample size described in
   the codebook.
2. Inspect `placement_type` with `str()` and `attributes()` before doing anything else with it.
3. Create `placement_type_label` with `mutate()` + `as_factor()`, preserving the original column.
4. Produce a verification table (`count()` or `table()`) showing code-to-label correspondence.
5. Now open `child_welfare_pilot_dirty.csv` (a deliberately imperfect teaching version of the same
   simulated data — **not** real or restricted data) and inspect `placement_type` there too. You
   should find at least one value that does not match any of the four governed codes. Describe, in
   plain language, what you would need to do before that row could be safely analyzed. You do not
   need to fix the dirty file — this is an inspection and reasoning exercise.

## KNOWLEDGE + APPLICATION PRACTICE

In your own words (2–4 sentences), answer:

- What does `placement_type` represent for a simulated child welfare case, and why does it matter
  that placement settings are categories rather than a numeric scale?
- Using the phrase **"In this simulated dataset…"**, describe the distribution of placement
  settings you found (e.g., which category was most common). Do not describe this as a real or
  observed population pattern.

## MASTERY CHECK

You have met this module's goal when you can, using `child_welfare_pilot_clean.sav`:

- Import the data and correctly identify `placement_type` as a labelled variable before converting
  it.
- Produce a verified `placement_type_label` factor that preserves the original coded column.
- Explain, without hedging, why treating `placement_type` as a numeric quantity would be a mistake.
- State one thing you can responsibly say about the simulated placement-setting distribution, and
  one thing you cannot say about it.

---
*Data source: SIM-CW-001 (wholly simulated). See `child_welfare_pilot_codebook.md` and
`child_welfare_pilot_data_dictionary.csv` for the full variable list.*
