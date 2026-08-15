# SIM-CW-001 Codebook

In this simulated dataset, each row represents one simulated child welfare case
(`child_case`). SIM-CW-001 is SIMULATED teaching data and must never be represented as real,
deidentified, or observed population data.

| Variable | Type | Description |
|---|---|---|
| child_id | string | Synthetic case identifier (CW-0001 ... CW-0300). Not related to placement_count by design. |
| age_at_entry | integer (0-17) | Simulated age in years at entry into care. |
| race_ethnicity | categorical | Simulated race/ethnicity category. |
| placement_type | categorical (1-4) | 1 = Kinship foster home, 2 = Nonrelative foster home, 3 = Group home, 4 = Institution. |
| placement_count | integer | Simulated number of placements; designed to have a modest relationship with age_at_entry. |
| length_of_stay_days | integer | Simulated days in care. |
| disability_status | Yes/No/98 | Simulated disability indicator; 98 = Unknown. |
| prior_removal | Yes/No | Simulated indicator of a prior removal episode. |
| exit_reason | categorical/99 | Simulated exit reason; 99 = Not Reported. |

## Missingness / Special Codes

- 98 = Unknown (disability_status)
- 99 = Not Reported (exit_reason)

## Clean vs. Dirty Files

`child_welfare_pilot_clean.csv` / `.sav` contain the designed simulated values, including the
intentional 98/99 special codes above. `child_welfare_pilot_dirty.csv` additionally contains
deliberately introduced data-quality issues (inconsistent capitalization, stray whitespace, an
out-of-range placement_type code, blank cells, and one duplicated row) for student
verification and data-cleaning practice.
