# Fixed Tuition Cohort Audit (Python, pandas, Oracle SQL)

An automated audit of a university's **fixed-tuition program** records in the Ellucian Banner student information system. The pipeline works out the fixed-tuition cohort each eligible student *should* hold for every term, compares that with what Banner actually holds, and produces ready-to-load correction files for the registrar's office.

> **Note:** This is a sanitized version of production code. Connection details come from environment variables, outputs are cleared, and no student data is included.

## The problem

North Carolina state law (N.C. Gen. Stat. § 116-143.9, in effect from Fall 2016) requires UNC System institutions to guarantee in-state undergraduates a fixed tuition rate for up to 8 semesters of continuous enrollment. Because the guarantee is set by statute, errors are compliance problems as well as billing ones: a student charged the wrong rate is either overcharged against the law or undercharged at the institution's expense. Each student is assigned a cohort code (for example `FT1718`) that sets their rate. Over time, that code has to stay right as students:

- transfer in with prior credit (which uses up part of the 8-term window),
- have transfer credit **change after enrollment** (repeat courses, programs which award transfer credits for completing coursework at UNCG),
- take breaks in enrollment (continuous-enrollment rules),
- graduate or start a second degree, or
- use up their 8 terms.

Keeping these codes right by hand across years of terms and thousands of students is error-prone. This project rebuilds the expected state from the source data and flags every mismatch.

## Impact

The first full run found errors in **every term** since the program began. In total it identified **tens of thousands of records** that needed correcting, which were cleaned up through bulk-loadable correction files instead of by hand. Each later run catches new mismatches as student records change.

## Approach

1. **Extract:** 7 Banner tables are pulled with SQL through `oracledb` and SQLAlchemy: registration (`SFRSTCR`), student level/type/residency (`SGBSTDN`), degrees (`SHRDGMR`), transfer hours (`SHRLGPA`), second-degree attributes (`SGRSATT`), existing cohorts (`SGRCHRT`) and IDs (`SPRIDEN`).
2. **Define the population:** in-state undergraduates who are new, transfer or re-admit students, registered in Fall 2016 or later, not second-degree students, and not yet graduated.
3. **Rebuild each student's term history:** effective-dated records are lined up with registered terms using `pd.merge_asof`, so each term carries the attributes that were in force at the time.
4. **Count active terms:** a running count of qualifying semesters per student. Transfer credit is converted into "used" semesters (15 credit hours = 1 term). Transfer hours are read from the student's current record on every run and applied to their whole history. So when credit is awarded late (for example, nursing credit granted after required coursework), the next run recalculates the student's term counts and expiration and flags any cohort code that is now wrong.
5. **Apply the inactivation rules:**
   - `FTEX`: expired, more than 8 active terms
   - `FTIN`: ineligible because the student graduated, started a second degree or moved to graduate level
   - `FTCE`: broke continuous enrollment (a gap of more than about 7 months between terms)
6. **Assign the expected cohort code** from the academic year of entry (Spring belongs to the prior academic year, Summer and Fall to the next).
7. **Reconcile:** expected cohorts, inactivations and end terms are joined against the codes in Banner. Edge cases (students holding 2 or 3 overlapping codes) are resolved, and the result is reduced to the minimum set of change rows.
8. **Output:** mismatches are split into **deletes**, **cohort adds** and **inactivations**. Each set is written as population-selection CSVs (one per term and code) for bulk loading into Banner. Single-student cases go to separate files for manual entry.

## Skills demonstrated

- SQL against an enterprise Oracle database (Ellucian Banner)
- Advanced pandas: `merge_asof` on effective-dated records, grouped forward-fills, custom `groupby().apply` state machines
- Turning complex, multi-year policy rules into deterministic code
- Data reconciliation and producing correction files people can act on

## Running it

Requires access to a Banner Oracle database and the Oracle Instant Client.

```bash
pip install -r requirements.txt
cp .env.example .env   # then fill in your values and load them into your shell
jupyter lab fixed_tuition_audit.ipynb
```

| Variable | Purpose |
|---|---|
| `BANNER_DB_HOST` | Oracle host |
| `BANNER_DB_PORT` | Port (default `1521`) |
| `BANNER_DB_SERVICE` | Oracle service name |
| `BANNER_DB_USER` | Username (you are prompted if it is unset) |
| `ORACLE_CLIENT_DIR` | Path to the Oracle Instant Client |

The password is always entered at a prompt through `getpass` and is never stored.
