# CivicLedger

Sixteen years of Chicago's city budget, from 31 files that did not match, put into one database. The totals agree to the cent.

![Chicago's budget from 2011 to 2026](docs/images/budget.svg)

## The problem

The city publishes one file per year, and the layout keeps changing. The same column has three names. One heading is misspelled for eight years. One file contains its own totals, so a simple load counts $8.48 billion four times.

## What it does

1. Maps each file to one layout. The rules are in [one settings file](config/mapping.yaml), not in code.
2. Checks each row with nine rules and lists every exception.
3. Compares the result with the source.

| Check | Result |
|---|---|
| Source total equals loaded total | 61 of 61 match, $0.00 difference |
| The city's own subtotals | 15 of 15 match |
| Last year's budget as quoted a year later | 11 of 15 years match for local funds |

The third row is a finding: in four years the city's later figures differ from what the council adopted.

## Run it

```bash
git clone https://github.com/rajmodi262/CivicLedger.git
cd CivicLedger
pip install -r requirements.txt
python -m civicledger.warehouse
python -m pytest
```

A full run takes about 15 seconds. 24 tests use the real data.

## Data model

```mermaid
erDiagram
  dim_fund ||--o{ fact_appropriation : pays
  dim_department ||--o{ fact_appropriation : spends
  dim_account ||--o{ fact_appropriation : "is for"
  dim_coa ||--o{ fact_appropriation : "full code"
  dim_fund {
    text fund_code
    text fund_description
    text fund_type
    text first_year
    text last_year
  }
  dim_department {
    text department_code
    text department_description
    text first_year
    text last_year
  }
  dim_account {
    text account_code
    text account_description
    text first_year
    text last_year
  }
  dim_coa {
    text coa_key
    text fund_code
    text department_code
    text authority_code
    text account_code
  }
  fact_appropriation {
    text fiscal_year
    text stage
    text measure
    text coa_key
    text amount
    text source_file
    text source_row
  }
```

## Limits

- It shows the planned budget, not what was spent.
- Grant funds cannot be compared across years, because the city gives them new codes each year.
- It shows where figures differ. It does not explain why.

Data: [City of Chicago Data Portal](https://data.cityofchicago.org). More: [full description](docs/FULL_README.md). Licence: [MIT](LICENSE)
