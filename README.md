# Excelerate Program Analytics Dashboard

An end-to-end data analytics project that turns three raw program datasets into a validated, interactive Looker Studio dashboard. It was built by Team 1 during the **Excelerate Data Visualization Associate Internship** (November 2026).

## Table of Contents
1. [Problem Statement](#problem-statement)
2. [Objectives](#objectives)
3. [Datasets](#datasets)
4. [Tech Stack](#tech-stack)
5. [Architecture](#architecture)
6. [Methodology](#methodology)
7. [Data Validation](#data-validation)
8. [KPI Definitions](#kpi-definitions)
9. [Dashboard Overview](#dashboard-overview)
10. [Key Findings](#key-findings)
11. [Limitations](#limitations)
12. [Recommendations](#recommendations)
13. [Repository Structure](#repository-structure)
14. [How to Reproduce](#how-to-reproduce)
15. [Data Privacy](#data-privacy)
16. [Team](#team)

---

## Problem Statement

Excelerate runs learning programs and holds its records in three separate sources: enrollments, learner demographics, and organization programs. Without a connected and validated view of this data, it is difficult to answer basic questions:

- How many people sign up, and for which programs?
- How are applications distributed across statuses?
- Who are the learners (age, gender, location, background)?
- How is funding distributed across programs?
- How are sign-ups and applications changing over time?

The raw data also contains quality issues: ambiguous date formats, mismatched ID formats between tables, missing and negative values, and inconsistent category labels. These had to be found, documented, and handled **without hiding or silently correcting the source records**.

## Objectives

1. Import and profile the three source datasets in PostgreSQL.
2. Integrate the datasets into one row-preserving analytical model.
3. Validate data quality and document every transformation and assumption.
4. Define clear KPIs with stated denominators and a fixed reference date.
5. Build an interactive, five-page Looker Studio dashboard powered by SQL-validated aggregates.
6. Produce evidence-based findings and actionable recommendations.

## Datasets

| Source sheet | PostgreSQL table | Rows | Content |
|---|---|---|---|
| Registration_Enrollments | `registration_enrollments` | 36,998 | Enrollment activity, statuses, dates, lead time, completion labels, match confidence |
| Learners_Demographics | `learners_demographics` | 31,412 | Age, gender, country, degree level, major |
| Organization_Programs | `organization_programs` | 32,319 | Program name, category, funding category, duration, host country |

The enrollment table is the **model grain**: one row per `enrollment_pk`.

## Tech Stack

| Layer | Tool |
|---|---|
| Source data | Excel workbook (`.xlsx`) / CSV |
| Database and validation | PostgreSQL, pgAdmin, SQL |
| Aggregate hosting | Supabase (PostgreSQL), `looker` schema with a SELECT-only reader role |
| Visualization | Google Looker Studio |
| Documentation | Markdown, PDF reports |

## Architecture

```text
Excel workbook (3 sheets)
        |
        v
PostgreSQL: raw tables (all columns kept as TEXT, source never modified)
        |
        v
Canonical candidate integration (LEFT JOINs) + strict date model
        |
        v
Validation queries Q01-Q13 (pgAdmin / SQL)
        |
        v
14 aggregate tables (grouped counts only, no learner-level records)
        |
        v
Supabase (looker.* schema, SELECT-only reader)
        |
        v
Looker Studio dashboard (5 pages, interactive filters)
```

## Methodology

**1. Setup and exploration (EDA)**
- Imported the three sheets into separate PostgreSQL tables with raw columns stored as `TEXT` to preserve mixed formats.
- Profiled each dataset independently: row counts, blanks, category distributions, dates, ages, and lead times.
- Documented 12 data-quality observations without cleaning or removing source records.

**2. Integration and cleaning**
- Matched enrollments to learners and programs using the observed ID wrapper formats. Reference matching improved at each normalization step:

| Matching stage | Learner references matched | Program references matched |
|---|---|---|
| Raw exact match | 9,106 (24.6%) | 9,130 (24.7%) |
| Trim + case | 13,768 (37.2%) | 13,778 (37.2%) |
| Trim/case + suffix removal | 23,040 (62.3%) | 23,029 (62.2%) |
| All observed wrappers removed | 36,998 (100%) | 36,998 (100%) |

- Used `LEFT JOIN` from the enrollment table so that no enrollment rows are lost.
- Applied only conservative category standardization (case and outer-space variants). Raw and standardized labels are both kept.
- Built a strict date model: valid ISO/month-name dates are accepted, and ambiguous slash dates are excluded instead of guessed.

**3. Analysis and dashboard**
- Wrote validation queries Q01-Q13 covering integrity, statuses, completion labels, program performance, duration, demographics, funding, lead time, monthly trends, and quarterly changes.
- Loaded 14 aggregate tables into Supabase and connected them to Looker Studio.
- Built five dashboard pages with three interactive filters.

## Data Validation

| Check | Result |
|---|---|
| Enrollment rows preserved in analytical model | 36,998 |
| Distinct enrollment IDs | 36,998 |
| Rows multiplied by joins | 0 |
| Raw enrollment fields changed | 0 |
| Missing or extra enrollment IDs vs source | 0 |
| Learner and program reference matches | 36,998 / 36,998 |
| Dashboard totals vs saved SQL outputs | Reconciled |

Example read-only check:

```sql
SELECT 'registration_enrollments' AS table_name, COUNT(*) AS row_count
FROM week1.registration_enrollments
UNION ALL SELECT 'learners_demographics', COUNT(*)
FROM week1.learners_demographics
UNION ALL SELECT 'organization_programs', COUNT(*)
FROM week1.organization_programs;
```

> The ID matching rule is based on the observed formats in these specific files. It is **not** a universal identity rule for other systems.

## KPI Definitions

| KPI | Calculation | Result |
|---|---|---|
| Sign-up records | Count of enrollment records | 36,998 |
| Accepted/Enrolled records | Application status is accepted or enrolled | 16,651 |
| Recorded Completed labels | Completion label = Completed, within Accepted/Enrolled | 6,717 |
| Completed-label share | `SUM(recorded_completed_labels) / SUM(accepted_or_enrolled_records) * 100` | 40.34% |
| Uniquely dated sign-ups | Valid, unambiguous dates only | 34,308 |
| Uniquely dated applications | Valid, unambiguous dates only | 34,381 |

**Important:** the 40.34% is a share of *recorded labels*, not a verified program completion rate. Per-program percentages are never summed.

## Dashboard Overview

| Page | Content |
|---|---|
| 1. Overview | KPI cards, program sign-ups, and recorded Completed labels |
| 2. Program Performance | Accepted/Enrolled ranking and program detail table |
| 3. Learners & Funding | Learner age groups and funding by host country |
| 4. Trends | Monthly sign-up and application trends |
| 5. Status & Lead Time | Application status counts and lead-time summary |

**Interactive filters:** Program Name, Funding Category, Month Start.

<!-- Add screenshots: ![Overview](images/dashboard_overview.png) -->

## Key Findings

- **Enrollment status:** Accepted (8,341, 22.5%) and Enrolled (8,310, 22.5%) are the largest groups. The other five labels (pending, completed, withdrawn, applied, rejected) each hold about 11%. These are labels, not a validated funnel.
- **Programs:** *International Business & Trade Analytics* has the most sign-ups (1,023). *Cloud Security & Defense Architecture* has the most recorded Completed labels (195).
- **Learners:** Among 21,799 distinct referenced learners, 18-24 is the largest age group (14,727), followed by 25-34 (5,385).
- **Funding:** Fully Funded 14,931, Partial Scholarship 7,492, PARTIAL 7,181, Self-Funded 7,394. These are record counts, not money.
- **Completion labels (within Accepted/Enrolled):** Completed 6,717, In Progress 6,745, Dropped Out 3,189.
- **Lead time:** mean 15.08 days, median 7, range -2 to 90. All 3,119 negative values equal exactly -2.
- **Program identity:** 32,319 program keys group under only 40 display names (up to 882 keys under one name), so names cannot serve as unique program IDs.

## Limitations

- **Date ambiguity:** 2,690 sign-up and 2,617 application dates have two valid readings and are excluded from monthly trends.
- **Coverage:** sign-up dates end on 8 April 2026 and application dates end on 7 July 2026. Zero counts after those dates reflect missing coverage, not stopped activity.
- **Lead time:** the meaning of the field and of the -2 values is undocumented, so these values are described rather than corrected.
- **Outcomes:** status timing, eligibility, and cohort rules are undefined, so no official completion rate is reported.
- **Funding:** categories only. `PARTIAL` and `Partial Scholarship` are kept separate because their equivalence is unconfirmed.
- **Static snapshot:** the dashboard uses saved aggregates, not a live mirror of the source database.

## Recommendations

1. **Completion measurement:** define eligible cohorts and status timing, then calculate a cohort completion rate with a stable denominator.
2. **Lead-time field:** document what it measures and why -2 occurs.
3. **Program identity:** use the program primary key in the model and maintain a display-name crosswalk.
4. **Learner data quality:** add intake validation for missing and negative ages.
5. **Date coverage:** show the data refresh date and ambiguity totals next to trend charts, and capture dates in an unambiguous format.
6. **Dashboard release:** test all filters in selected and reset states, and verify access with a reviewer account.


## How to Reproduce

1. **Create the schema** in PostgreSQL and import the three source sheets as raw `TEXT` tables.
2. **Run the integration SQL** to create the canonical candidate view and the strict date model.
3. **Run validation queries Q01-Q13** and export the grouped results as aggregate CSVs.
4. **Create the aggregate tables** in Supabase (`looker` schema), import the CSVs, and grant a SELECT-only reader role.
5. **Connect Looker Studio** using the PostgreSQL connector (Supabase Session pooler, SSL enabled), one data source per table or view.
6. **Rebuild the dashboard pages** and filters as described above, and verify each total against the matching SQL output.

### Other Team Members

Prince Boame, Uchenna Victory, Opeyemi Oyeyemi, Daniel Aremo, Saima Mahveen, Dolapo Anwo, Okoli Jacinta C.
