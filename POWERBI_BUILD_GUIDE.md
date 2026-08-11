# Step-by-Step: Build the Security Compliance Dashboard in Power BI Desktop

Total time: ~30 minutes. Power BI Desktop is free — download from
https://www.microsoft.com/en-us/download/details.aspx?id=58494 if you don't
already have it installed.

---

## Step 1 — Import the data (3 min)

1. Open Power BI Desktop.
2. **Home → Get Data → Text/CSV**.
3. Select `vuln_data.csv`.
4. In the preview window, confirm the data types look right:
   - `DiscoveredDate` and `RemediatedDate` should auto-detect as **Date**.
   - `SLA_Days` and `DaysToRemediate` should be **Whole Number**.
5. Click **Load** (not Transform — the data is already clean).

---

## Step 2 — Create the DAX measures (5 min)

1. In the **Fields** pane on the right, right-click `vuln_data` → **New Measure**.
2. Copy each formula from `dax_measures.md` one at a time, paste into the
   formula bar, press Enter.
3. Repeat for all 8 measures. They'll appear as calculator-icon fields under
   the `vuln_data` table.

Tip: build `Total Vulnerabilities` and `Remediated Vulnerabilities` first —
`% Compliant` references them.

---

## Step 3 — Build the visuals (15 min)

### Visual 1: KPI Card — Overall Compliance %
1. **Insert → Card** (or Visualizations pane → Card icon).
2. Drag `% Compliant` into the Fields well.
3. Format pane → turn on **Data label → Display units: None**, format as
   percentage.
4. Rename the visual title to "Overall Compliance Rate".

### Visual 2: Stacked Bar Chart — Vulnerabilities by Department & Severity
1. Insert a **Stacked Bar Chart**.
2. Y-axis: `Department`. X-axis: `Total Vulnerabilities` (or just `Count of VulnID`).
3. Legend: `Severity`.
4. Format → Data colors: set Critical = red, High = orange, Medium = yellow,
   Low = green (matches standard risk heat-map convention — mention this in
   your README, it's a small detail interviewers notice).

### Visual 3: Line Chart — Vulnerabilities Discovered Over Time
1. Insert a **Line Chart**.
2. X-axis: `DiscoveredDate` (set to continuous, monthly granularity —
   right-click the field on the axis → change to Month if it defaults to a
   date hierarchy).
3. Y-axis: `Total Vulnerabilities`.
4. Optional: add a second line for `Remediated Vulnerabilities` using
   `RemediatedDate` on a secondary axis, or keep it simple with just one line
   for the 30-minute version.

### Visual 4: Gauge or Card — SLA Breach Rate
1. Insert a **Gauge** visual.
2. Value: `% SLA Breach Rate`.
3. Set the Minimum to 0, Maximum to 1, and a target line at ~0.05 (5%) to
   represent an acceptable SLA breach threshold.

### Visual 5: Table — Open Critical/High Items (the "action list")
1. Insert a **Table** visual.
2. Columns: `VulnID`, `Title`, `Department`, `Severity`, `DiscoveredDate`,
   `ControlMapping`.
3. Add a filter on this visual: `Status = Open` AND `Severity` in
   `{Critical, High}`.
4. This is the "what leadership needs to act on this week" view — a real GRC
   report always ends with this kind of prioritized list.

---

## Step 4 — Add slicers (3 min)

1. Insert a **Slicer** for `Department`.
2. Insert a **Slicer** for `Severity`.
3. Arrange them at the top of the canvas so all visuals filter together.

---

## Step 5 — Polish and title (2 min)

1. Add a text box at the top: "Security Compliance & Vulnerability
   Management Dashboard — [Your Name]".
2. Add a subtitle: "Mock dataset for portfolio demonstration purposes."
   (Important — be upfront that it's illustrative data, not a real
   organization's data. This is a strength, not a weakness — it shows
   discretion with sensitive data.)
3. **File → Save As** → `security_compliance_dashboard.pbix`.

---

## Step 6 — Export a screenshot and publish to GitHub (2 min)

1. Take a full-window screenshot of the report canvas (Snipping Tool /
   Cmd+Shift+4). Save as `dashboard_screenshot.png`.
2. Place these files in your repo folder:
   ```
   security-compliance-dashboard/
   ├── README.md
   ├── vuln_data.csv
   ├── dax_measures.md
   ├── POWERBI_BUILD_GUIDE.md
   ├── security_compliance_dashboard.pbix
   └── dashboard_screenshot.png
   ```
3. From the folder:
   ```bash
   git init
   git add .
   git commit -m "Add security compliance dashboard (Power BI)"
   git branch -M main
   git remote add origin https://github.com/<your-username>/security-compliance-dashboard.git
   git push -u origin main
   ```

---

## If you want to go further (optional, +10 min)

- Add a **What-If parameter** for "target SLA compliance %" and show a
  variance card — demonstrates you can build interactive scenario tools.
- Publish to the Power BI Service and embed a live link in your README
  instead of just a screenshot (requires a free Power BI account).
