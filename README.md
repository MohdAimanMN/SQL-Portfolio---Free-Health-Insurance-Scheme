# 2026 Scheme Eligibility Processing (T-SQL)

> **Portfolio project.** This repository shows the SQL I use to build the yearly eligible-member list for a free social health protection scheme. Database, table and file names have been made generic, bank names are replaced with codes, and no record counts or personal data are included.

## Walkthrough Video

A 90-second animated overview of the full process, from data received to a member's first claim:

https://github.com/user-attachments/assets/415916d6-cb04-4bcd-9a73-0069af6ef409

## Overview

**The Scheme** is a free social protection programme that gives eligible Malaysian citizens insurance/takaful coverage. Every year, applicant data for the coming coverage year is received in four phases (P1 to P4). This script turns those phases into one clean eligible-member list for 2026, ready to be uploaded to the core takaful system (IBM AS400).

The script is written as a step-by-step working file. Each step creates a temp table, followed by check queries (row counts, `TOP (10)` samples, distinct values) so every stage can be verified before moving on.

## Processing Flow

| Step | What happens | Output |
|---|---|---|
| 1. Split by category | Each phase is split into categories (single, senior citizen with no kin, household applicant, household spouse, single parent), with and without disability | `#P1_SingleNoSpouse`, `#P2_HH_Case_4_...`, etc. |
| 2. Standardise columns | Every category is mapped to the same 19-column layout: name, gender, address, bank code, age and source label | same temp tables |
| 3. Apply age bands | Each category keeps only records inside its age band, then all categories in a phase are combined with `UNION` | `#P1_AllEligibilityCriteriaCombined` … `#P4_...` |
| 4. Combine phases | P1 to P4 are combined into one table | `#AllEligibilityCriteriaCombined` |
| 5. Deduplicate | One row per NRIC | `..._DuplicateRemoved` |
| 6. Exclusions | Non-citizen spouses, sanctioned persons, non-citizens and the claims negative list are removed | `..._ClmNegListRmvd` |
| 7. New vs returning | Compared against every prior year's eligible list | `#TEMPNewtoScheme` |
| 8. Publish | Final list created, then split into two upload files for the core system | `Eligible_2026`, `CoreUpload_New`, `CoreUpload_Returning` |
| 9. Data fixes | Default values for blank address fields, name corrections | `Eligible_2026` |

Scale: each phase holds roughly 3–4 million records, and the final list is around 10 million members. A full run takes about 30–45 minutes.

## Eligibility Rules

Age is calculated as **age next birthday (ANB)** for the 2026 coverage year.

| Category | Age band (ANB) |
|---|---|
| Single, no spouse | 22–66 |
| Senior citizen, no kin | 22–66 |
| Any of the above with disability | 19–66 |
| Household applicant or spouse (Malaysian citizen) | 19–66 |
| Single parent, no children | 19–66 |

Spouses who are permanent residents or non-citizens are excluded. The Malaysian applicant in that household is still covered.

## Key Techniques

### 1. Age from two sources

Age is derived from the NRIC and, separately, from the date-of-birth field. The two-digit year picks the century, and anyone born on 1 January gets +1.

```sql
CASE WHEN substring(Applicant_IDNumber, 3, 2) = '01' AND substring (Applicant_IDNumber, 5, 2) = '01'
     THEN CASE WHEN CAST(LEFT(Applicant_IDNumber, 2) AS INT) < 20
               THEN 2026 - CONCAT('20', LEFT(Applicant_IDNumber, 2))*1 + 1
               ELSE 2026 - CONCAT('19', LEFT(Applicant_IDNumber, 2))*1 + 1 END
     ELSE CASE WHEN CAST(LEFT(Applicant_IDNumber, 2) AS INT) < 20
               THEN 2026 - CONCAT('20', LEFT(Applicant_IDNumber, 2))*1
               ELSE 2026 - CONCAT('19', LEFT(Applicant_IDNumber, 2))*1 END
END AS ANB_FromNRIC
```

The age bands use `ANB_FromDateofBirth`. `ANB_FromNRIC` is used as a cross-check, and records where the two differ are reviewed:

```sql
SELECT * FROM #AllEligibilityCriteriaCombined_ WHERE ANB_FromDateofBirth != ANB_FromNRIC
```

### 2. Age bands applied per category, then combined

```sql
SELECT x.* INTO #P1_AllEligibilityCriteriaCombined
FROM (
    SELECT * FROM #P1_SingleNoSpouse          WHERE ANB_FromDateofBirth >= 22 AND ANB_FromDateofBirth <= 66
    UNION
    SELECT * FROM #P1_SingleNoSpouse_Disabled WHERE ANB_FromDateofBirth >= 19 AND ANB_FromDateofBirth <= 66
                                                AND Indicator_DisabilityStatus_ = 'Y'
    UNION
    SELECT * FROM #P1_Household_Applicant_with_Spouse WHERE ANB_FromDateofBirth >= 19 AND ANB_FromDateofBirth <= 66
    -- ... one line per category
) x
```

### 3. Address splitting without a function

Some phases deliver the address as one long text field, but the core system needs three lines of at most 30 characters. A chain of `CROSS APPLY` steps finds the last space before character 30, so words are never cut in half:

```sql
CROSS APPLY (SELECT s = LTRIM(RTRIM(t.Address))) AS a
CROSS APPLY (
    SELECT break_at =
        CASE WHEN LEN(a.s) <= 30 THEN LEN(a.s)
             ELSE CASE WHEN CHARINDEX(' ', REVERSE(LEFT(a.s, 30))) = 0 THEN 30
                       ELSE 30 - CHARINDEX(' ', REVERSE(LEFT(a.s, 30))) + 1 END
        END
) AS b1
CROSS APPLY (
    SELECT head = NULLIF(LTRIM(RTRIM(LEFT(a.s, b1.break_at))), ''),          -- AddressLine1
           tail = NULLIF(LTRIM(SUBSTRING(a.s, b1.break_at + 1, 8000)), '')   -- carried to line 2
) AS c1
-- repeated for lines 2 and 3
```

Because it is set-based, it runs across millions of rows without a user-defined function.

### 4. Bank code mapping

Bank names arrive as free text. They are mapped to the two-digit codes the core system expects:

```sql
CASE
    WHEN Applicant_BankName = 'BANK 01' THEN '01'
    WHEN Applicant_BankName = 'BANK 02' THEN '02'
    -- ...
    ELSE ' '
END AS BankName
```

### 5. Deduplication

The same person can appear in more than one phase, so one row is kept per NRIC:

```sql
;WITH Ranked AS (
    SELECT NRIC, FullName, DateofBirth, Gender, AddressLine1, AddressLine2, AddressLine3,
           Postcode, City, State, MobileNumber, EmailAddress, BankName, BankAccountNumber, MaritalStatus,
           ROW_NUMBER() OVER (PARTITION BY NRIC ORDER BY (SELECT NULL)) AS rn
    FROM #AllEligibilityCriteriaCombined_
)
SELECT * INTO #AllEligibilityCriteriaCombined_DuplicateRemoved
FROM Ranked
WHERE rn = 1;
```

### 6. Exclusion chain

Each exclusion writes a new temp table, so the effect of every list can be counted on its own:

```sql
SELECT * INTO #..._DuplicateRemoved_SanctionedRemoved
FROM #..._DuplicateRemoved
WHERE NRIC NOT IN (SELECT NRIC FROM [WorkingDB].[dbo].[SanctionedPersons])

SELECT * INTO #..._SanctionedRemoved_NonCitizen
FROM #..._DuplicateRemoved_SanctionedRemoved
WHERE NRIC NOT IN (SELECT NRIC FROM [WorkingDB].[dbo].[NonCitizen])

SELECT * INTO #..._NonCitizen_ClmNegListRmvd
FROM #..._SanctionedRemoved_NonCitizen
WHERE NRIC NOT IN (SELECT NRIC FROM [WorkingDB].[dbo].[ClaimsNegativeList])
```

### 7. New vs returning members

Every previous year's eligible list is combined, then the 2026 list is split into two upload files:

```sql
SELECT x.* INTO #TEMP_AllYears
FROM (
    SELECT '2019' AS EligibilityYear, * FROM [EligibilityDB].[dbo].[Eligible_2019]
    UNION
    -- ... one line per year
    SELECT '2025' AS EligibilityYear, * FROM [EligibilityDB].[dbo].[Eligible_2025]
) x

SELECT * INTO [WorkingDB].[dbo].[CoreUpload_New]
FROM [EligibilityDB].[dbo].[Eligible_2026] WHERE NRIC NOT IN (SELECT NRIC FROM #TEMP_AllYears)

SELECT * INTO [WorkingDB].[dbo].[CoreUpload_Returning]
FROM [EligibilityDB].[dbo].[Eligible_2026] WHERE NRIC IN (SELECT NRIC FROM #TEMP_AllYears)
```

New members are then checked by date of birth and marital status, to confirm they are mainly people who have just entered the age band.

### 8. Default values for the core system

The core system (IBM AS400) rejects a record if mandatory address fields are blank. These members are still eligible, so the blanks are filled with obvious placeholder values instead of being dropped:

```sql
UPDATE [EligibilityDB].[dbo].[Eligible_2026] SET AddressLine1 = 'AddressLine1' WHERE AddressLine1 = ''
UPDATE [EligibilityDB].[dbo].[Eligible_2026] SET Postcode     = '10000'        WHERE Postcode     = ''
UPDATE [EligibilityDB].[dbo].[Eligible_2026] SET City         = 'City'         WHERE City         = ''
UPDATE [EligibilityDB].[dbo].[Eligible_2026] SET State        = 'State'        WHERE State        = ''
```

Placeholder text that is clearly not a real address keeps these records easy to find and correct later.

### 9. Name corrections

A small number of misspelled names are corrected from reference data:

```sql
UPDATE e
  SET e.FullName = c.CorrectedName
FROM [EligibilityDB].[dbo].[Eligible_2026] e
JOIN #NameCorrections c ON c.NRIC = e.NRIC
```

## Output Table

`[EligibilityDB].[dbo].[Eligible_2026]`, also split into `CoreUpload_New` and `CoreUpload_Returning` for upload.

| Column | Description |
|---|---|
| NRIC | Malaysian ID number (one row per member) |
| FullName | Member name |
| DateofBirth | Date of birth |
| Gender | 1 = Male, 2 = Female |
| AddressLine1–3 | Address, max 30 characters per line |
| Postcode, City, State | Address details |
| MobileNumber | Contact number |
| EmailAddress | Email |
| BankName | Two-digit bank code |
| BankAccountNumber | Account number for benefit payments |
| MaritalStatus | 1 = Married, 3 = Single |

## Source and Reference Tables

| Type | Tables |
|---|---|
| Input | `SRC_P1_TYPE_1` to `SRC_P4_TYPE_7` (one table per phase and category) |
| Reference | `SanctionedPersons`, `NonCitizen`, `ClaimsNegativeList` |
| History | `Eligible_2019` to `Eligible_2025` |
| Output | `Eligible_2026`, `CoreUpload_New`, `CoreUpload_Returning` |

## Possible Improvements

If I rebuilt this today, I would:

- **Make deduplication deterministic.** Order by phase and record completeness instead of `ORDER BY (SELECT NULL)`, so the same person always keeps the same record.
- **Use `NOT EXISTS` instead of `NOT IN`.** `NOT IN` returns no rows at all if the reference list contains a `NULL`.
- **Replace the hardcoded year.** Use a `@CoverageYear` variable instead of `2026` and `'25'`, so the script can be reused each year without edits.
- **Turn the repeated blocks into a stored procedure.** The four phases repeat the same logic; one parameterised procedure with a run log would be shorter and easier to maintain.

## Repository Structure

```
├── README.md
└── 2026_SchemeEligibility.sql
    ├── P1 to P4 processing (split by category, standardise, apply age bands)
    ├── Combine phases and exclude non-citizen spouses
    ├── Deduplicate
    ├── Exclusions (sanctions, non-citizens, claims negative list)
    ├── New vs returning members
    ├── Create Eligible_2026 and core-system upload files
    └── Data fixes (address defaults, name corrections)
```

Requires SQL Server 2016 or later.

## Author

**Aiman MN** · [LinkedIn](https://linkedin.com/in/aimanmn) · [GitHub](https://github.com/MohdAimanMN)

## Disclaimer

This is a portfolio piece, not official documentation of any government programme, insurer or system. Database, table and file names are generic, bank names are replaced with codes, and no member data or record counts are included. The code is shared for viewing only.
