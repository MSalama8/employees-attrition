# Employee Attrition

**Which department lost the most people?** Research & Development, with 133 departures.  
**Where did the largest share of employees leave?** Sales, where 92 of 446 employees left.

![Department comparison. R&D had 133 departures out of 961 employees (13.8%), Sales had 92 out of 446 (20.6%), and Human Resources had 12 out of 63 (19.0%).](attrition-by-department.png)

R&D had more than twice as many employees as Sales. Dividing departures by each department’s own headcount moves R&D from first place by count to last by rate.

We used pandas to check the [employee records](data/processed/employee_attrition_cleaned.csv) and designed a [PostgreSQL schema](sql/schema.sql) to compare departments, roles and workload. The figures above come from the cleaned CSV.

## How a join can add 204 rows

The file contains **102 managers** across three departments. In the [role lookup](sql/data.sql), the title `Manager` appears three times, once for each department.

| How we match a manager | Rows per manager | Manager rows | Total rows |
| :--- | ---: | ---: | ---: |
| Job title alone | 3 | 306 | 1,674 |
| **Job title and department** | **1** | **102** | **1,470** |

A manager in Sales should match only the Sales role. The loader includes both conditions when assigning the role ID.

```sql
JOIN departments d ON d.department_name = r."Department"
JOIN job_roles jr ON jr.job_role_name = r."JobRole"
                 AND jr.department_id = d.department_id
```

<details>
<summary><strong>Reproduce both joins with pandas</strong></summary>

Run this from the repository root using the included CSV. No database connection is needed.

```python
import pandas as pd

df = pd.read_csv("data/processed/employee_attrition_cleaned.csv")
keys = ["Department", "JobRole"]
roles = df[keys].drop_duplicates()

by_title = df.merge(roles, on="JobRole")
by_pair = df.merge(roles, on=keys, validate="many_to_one")

assert len(by_pair) == len(df) == df["EmployeeNumber"].nunique() == 1470
assert len(by_title) - len(by_pair) == 204
print(len(by_title), len(by_pair))  # 1674 1470
```

</details>

## Does the overtime gap hold within departments?

Overall, **30.5%** of employees who worked overtime left (127 of 416), compared with **10.4%** of those who did not (110 of 1,054). The same pattern appears in each department.

| Department | Worked overtime | No overtime |
| :--- | ---: | ---: |
| Sales | 48 / 128 · **37.5%** | 44 / 318 · 13.8% |
| Research & Development | 74 / 271 · **27.3%** | 59 / 690 · 8.6% |
| Human Resources | 5 / 17 · **29.4%** | 7 / 46 · 15.2% |

Only 17 people in HR worked overtime, so one more departure would change that group’s rate by nearly six percentage points. These comparisons describe the records we have. They cannot tell us whether overtime caused anyone to leave.

<details>
<summary><strong>Recalculate the rates from the cleaned CSV</strong></summary>

```python
import pandas as pd

df = pd.read_csv("data/processed/employee_attrition_cleaned.csv")
assert df["Attrition"].isin(["Yes", "No"]).all()
df["left"] = df["Attrition"].eq("Yes")

for group in [["Department"], ["OverTime"], ["Department", "OverTime"]]:
    summary = df.groupby(group)["left"].agg(employees="size", departures="sum")
    summary["attrition_pct"] = (100 * summary.departures / summary.employees).round(1)
    print(summary.sort_values("attrition_pct", ascending=False))
```

</details>

## Database design

The `employees` table holds one row per employee, including job level and attrition status. Each of the three detail tables uses `employee_id` as both its primary key and a foreign key. A left join to any of them preserves the employee count even when a detail record is missing.

```mermaid
erDiagram
    departments |o--o{ job_roles : groups
    departments |o--o{ employees : includes
    job_roles |o--o{ employees : classifies
    employees ||--o| salary_compensation : earns
    employees ||--o| performance : receives
    employees ||--o| attendance_workload : records
```

<details>
<summary><strong>PostgreSQL example · Rank departments by attrition rate</strong></summary>

After loading the employee and department tables, run this query to compare both measures. Grouping by department ID keeps departments distinct even if their names coincide.

```sql
SELECT
    d.department_name,
    COUNT(*) AS employees,
    COUNT(*) FILTER (WHERE e.attrition = 'Yes') AS departures,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE e.attrition = 'Yes') / COUNT(*),
        1
    ) AS attrition_pct
FROM employees AS e
JOIN departments AS d ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name
ORDER BY attrition_pct DESC, d.department_name;
```

</details>

## Rebuild the cleaned CSV

The [notebook](notebooks/01_data_preprocessing.ipynb) checks for missing values and duplicate rows, inspects `Attrition` and drops three constant columns from the [raw CSV](data/raw/employee_attrition_raw.csv). Removing `EmployeeCount`, `Over18` and `StandardHours` leaves **1,470 rows and 32 columns**.

Start in the repository root. Launch Jupyter inside `notebooks/` so the relative paths resolve, then run all cells.

```bash
python -m pip install notebook pandas numpy
cd notebooks
python -m notebook 01_data_preprocessing.ipynb
```

<details>
<summary><strong>PostgreSQL setup · Loader changes required</strong></summary>

The [schema](sql/schema.sql), [loader](sql/data.sql) and [analysis queries](sql/queries.sql) are separate scripts. Before running the loader, make these changes in a local copy.

1. Point `COPY employees_raw` at the **35-column raw CSV**. The staging table expects all 35 columns. The current path points to the 32-column export.
2. Use a path the PostgreSQL server can read, or use `\copy` in psql with a client-side path.
3. Remove `job_level` from the `job_roles` insert and the corresponding placeholder value from every tuple. Job level belongs to `employees`.

After loading, check that the employee table contains 1,470 distinct employees and 237 departures before comparing query results.

</details>

## Team

<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/SakrrDev">
        <img src="https://github.com/SakrrDev.png?size=100" width="65" alt="SakrrDev"><br>
        <b>Mohamed Sakr</b>
      </a><br>Project Owner
    </td>
    <td align="center">
      <a href="https://github.com/MSalama8">
        <img src="https://github.com/MSalama8.png?size=100" width="65" alt="MSalama8"><br>
        <b>Mohamed Salama</b>
      </a><br>Contributor
    </td>
    <td align="center">
      <a href="https://github.com/MostafaNabill1">
        <img src="https://github.com/MostafaNabill1.png?size=100" width="65" alt="MostafaNabill1"><br>
        <b>Mostafa Nabil</b>
      </a><br>Contributor
    </td>
    <td align="center">
      <a href="https://github.com/Godas2">
        <img src="https://github.com/Godas2.png?size=100" width="65" alt="Godas2"><br>
        <b>Goda</b>
      </a><br>Contributor
    </td>
    <td align="center">
      <a href="https://github.com/agabr7726-sketch">
        <img src="https://github.com/agabr7726-sketch.png?size=100" width="65" alt="agabr7726-sketch"><br>
        <b>Ali Jabr</b>
      </a><br>Contributor
    </td>
    <td align="center">
      <a href="https://github.com/Bodika-dev">
        <img src="https://github.com/Bodika-dev.png?size=100" width="65" alt="Bodika-dev"><br>
        <b>Abdelrahman</b>
      </a><br>Contributor
    </td>
  </tr>
</table>

[Original team repository](https://github.com/SakrrDev/employees-attrition)
