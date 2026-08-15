# M02 — Placement Stability

*Controlled Child Welfare pilot fixture (CUSW 415) — not the full nine-module course.*

## WHY THIS MATTERS

"Placement stability" is a core child welfare concept: how consistent is a child's living
situation while in care? Data systems approximate this with a count of placement moves. That count
is useful, but it is not the whole concept — a number can describe part of stability without fully
measuring it. This module teaches you to compute and interpret that count responsibly, without
overstating what it tells you.

## TECHNICAL SKILL

By the end of this module you will be able to:

- Import and inspect a simulated numeric variable, `placement_count`.
- Produce basic descriptive summaries (`count()`, `summarise()`) of that variable.
- Distinguish a single case's value from a summary computed across all cases.
- Verify a descriptive summary against the raw data before interpreting it.

## DOMAIN KNOWLEDGE

`placement_count` records the simulated number of placements a child experienced. A higher count
suggests more moves — which is generally read as *less* stability — but placement stability as a
child welfare construct also involves the *reasons* for moves, the *length* of each placement, and
the *child's own experience*, none of which a single count can capture on its own. This module
uses `placement_count` as one entry point into the stability construct, not as a complete
definition of it.

## PLAIN LANGUAGE

A single number ("this child had 3 placements") describes one case. A summary ("the average
number of placements in this simulated dataset was X") describes the whole group — no individual
case necessarily looks like the average. Confusing the two is one of the most common data-analysis
mistakes: do not report "the average child" as if it were a real case.

## ENGAGE

If you were told "a child in this program has, on average, 2.8 placements," what would that
*not* tell you about any specific child? Hold that question while you work through this module.

## EXECUTE

```r
library(dplyr)

cw <- read.csv("data/child-welfare-pilot/child_welfare_pilot_clean.csv",
                stringsAsFactors = FALSE)
```

**Step 1 — Inspect the variable before summarizing it.**

```r
str(cw$placement_count)
summary(cw$placement_count)
sum(is.na(cw$placement_count))
```

**Step 2 — Produce a descriptive summary.**

```r
cw %>%
  summarise(
    n           = n(),
    mean_pc     = mean(placement_count),
    median_pc   = median(placement_count),
    min_pc      = min(placement_count),
    max_pc      = max(placement_count)
  )
```

**Step 3 — Look at individual cases alongside the summary.**

```r
cw %>% select(child_id, placement_count) %>% head(10)
```

Compare a handful of individual `placement_count` values against the `mean_pc` you just computed.
Notice that most individual cases will not exactly equal the mean — that is expected, not an
error.

## EVALUATE

Does `n` from your summary equal the number of rows you expect for this dataset? Does
`min_pc`/`max_pc` fall within a plausible range for a placement count (i.e., a small non-negative
whole number, not something like 300 or -4)? If not, re-inspect the raw column before trusting the
summary.

## EXPLORE

Try `count(cw, placement_count)` to see the distribution rather than only the mean/median. Does
the distribution look symmetric, or is it skewed by a small number of cases with unusually high
`placement_count`? A mean alone can hide that kind of skew.

## DOMAIN CHECK

If someone said "children in this simulated dataset average 2.8 placements, so the program is
failing," what is missing from that claim? (Consider: no comparison group, no information about
placement reasons, no distinction between planned and unplanned moves, and — because this is
simulated data — no real program to evaluate at all.)

## VERIFY

1. **What am I asking R/software to do?** — compute the number of cases, and the mean, median,
   minimum, and maximum of `placement_count` across the simulated dataset.
2. **What does the variable/data represent?** — the simulated number of placement moves recorded
   for a child welfare case.
3. **How do I know the code/procedure did what I intended?** — `n` matches the expected sample
   size, `min_pc`/`max_pc` are plausible whole numbers, and spot-checking a few individual rows is
   consistent with the summary.
4. **What can I responsibly say/do with the result?** — you can describe the central tendency and
   spread of placement counts *in this simulated dataset*. You cannot claim this reflects real
   children, a real program's performance, or the full meaning of placement stability.

**Never assume code did what you intended simply because it ran without an error.**
`summarise()` will happily compute a mean of the wrong column if you mistype a variable name — the
inspection step in EVALUATE is what catches that, not the absence of an error message.

## WATCH FOR

- Do not report the mean/median as if it describes a specific child — it describes the group.
- `placement_count` alone is a partial proxy for placement stability, not a full measurement of
  it. Say so explicitly when you interpret it.
- Watch for skew: a few cases with very high `placement_count` can pull the mean upward while most
  cases look nothing like it. Report the median alongside the mean when this happens.
- Missing values, if any, must be accounted for (not silently dropped without comment) before you
  report `n`.

## CONNECT ACROSS TOOLS

The same "compute individual value vs. group summary, then compare" logic applies whether you are
using R's `summary()`, a spreadsheet's `AVERAGE()`/`MEDIAN()` functions, or SPSS's `DESCRIPTIVES`
procedure — the underlying statistical concept, and the same risk of over-generalizing a summary
to an individual case, is identical across tools.

## TECHNICAL PRACTICE

Using `child_welfare_pilot_clean.csv`:

1. Import the file and inspect `placement_count` (type, range, missingness) before summarizing it.
2. Produce a `summarise()` table with `n`, mean, median, min, and max.
3. Produce a distribution table with `count(cw, placement_count)`.
4. Select and print `placement_count` for 10 individual cases, and compare at least 3 of them
   against the group mean you computed.

## KNOWLEDGE + APPLICATION PRACTICE

In your own words (2–4 sentences), answer:

- Using **"In this simulated dataset…,"** describe the central tendency of `placement_count` and
  one thing about its spread (e.g., is it tightly clustered or does it include some high outliers?).
- Explain one reason `placement_count` alone should not be treated as a complete measure of
  placement stability.

## MASTERY CHECK

You have met this module's goal when you can, using `child_welfare_pilot_clean.csv`:

- Produce a verified descriptive summary of `placement_count` (n, mean, median, min, max).
- Correctly distinguish, in your own words, an individual case's value from the group summary.
- State one limitation of using `placement_count` alone as a stability measure.
- Make a claim about the simulated data using "In this simulated dataset…" language, with no
  causal or real-population claim attached.

---
*Data source: SIM-CW-001 (wholly simulated). See `child_welfare_pilot_codebook.md` and
`child_welfare_pilot_data_dictionary.csv` for the full variable list.*
