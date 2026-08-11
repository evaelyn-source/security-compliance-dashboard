# DAX Measures — Security Compliance Dashboard

These are the measures used in the dashboard. Create each one in Power BI via
**Table view (or Report view) → Home → New Measure**, then paste the formula.

---

### 1. Total Vulnerabilities
```dax
Total Vulnerabilities = COUNTROWS(vuln_data)
```
Basic count used as the denominator for several other measures.

---

### 2. Open Vulnerabilities
```dax
Open Vulnerabilities = 
CALCULATE(
    COUNTROWS(vuln_data),
    vuln_data[Status] = "Open"
)
```
Counts everything still unresolved as of the data snapshot.

---

### 3. Remediated Vulnerabilities
```dax
Remediated Vulnerabilities = 
CALCULATE(
    COUNTROWS(vuln_data),
    vuln_data[Status] = "Remediated"
)
```

---

### 4. % Compliant (Remediation Rate)
```dax
% Compliant = 
DIVIDE(
    [Remediated Vulnerabilities],
    [Total Vulnerabilities],
    0
)
```
The headline KPI for the executive card/gauge visual. `DIVIDE` is used instead
of `/` so it returns 0 instead of erroring on an empty filter context.

---

### 5. SLA Breaches
```dax
SLA Breaches = 
CALCULATE(
    COUNTROWS(vuln_data),
    vuln_data[SLA_Breached] = "Yes"
)
```

---

### 6. % SLA Breach Rate
```dax
% SLA Breach Rate = 
DIVIDE(
    [SLA Breaches],
    [Total Vulnerabilities],
    0
)
```

---

### 7. Average Days to Remediate
```dax
Avg Days to Remediate = 
AVERAGE(vuln_data[DaysToRemediate])
```
Note: blank values (still-open items) are automatically excluded by `AVERAGE`.

---

### 8. Critical/High Open (risk-weighted view)
```dax
Critical or High Open = 
CALCULATE(
    COUNTROWS(vuln_data),
    vuln_data[Status] = "Open",
    vuln_data[Severity] IN {"Critical", "High"}
)
```
Surfaces the vulnerabilities that matter most for a leadership-facing view —
low-severity backlog shouldn't dominate the headline risk number.

---

## Why these measures (talking points for the interview)

- **DIVIDE over `/`** — defensive DAX, avoids divide-by-zero errors when filters return an empty table.
- **CALCULATE with explicit filter arguments** — the standard pattern for conditional counts in DAX; shows you understand filter context, not just SUM/COUNT.
- **% Compliant and % SLA Breach Rate** are the two metrics a compliance leader actually asks for in a monthly risk review — this mirrors real GRC reporting cadence, not just a BI exercise.
