# Security Compliance & Vulnerability Management Dashboard

A Power BI dashboard simulating a monthly vulnerability and compliance
posture report — the kind of deliverable a Security Compliance / GRC Analyst
would present to leadership.

> **Note:** All data in this repo is synthetically generated for portfolio
> purposes and does not represent any real organization, system, or incident.

## Why this project

Vulnerability metrics and control-compliance percentages are core inputs to
GRC reporting — leadership needs to know open risk exposure, whether
remediation is happening within SLA, and which controls have gaps. This
dashboard turns a raw vulnerability export into that kind of decision-ready
view.

## What it shows

- **Overall compliance rate** — % of identified vulnerabilities remediated
- **Vulnerabilities by department and severity** — where risk concentrates
- **Discovery trend over time** — is the vulnerability backlog growing or shrinking
- **SLA breach rate** — how often remediation misses its target window
  (Critical: 7 days / High: 30 days / Medium: 60 days / Low: 90 days)
- **Prioritized action list** — open Critical/High items mapped to NIST CSF
  2.0 controls

## Screenshot

![Dashboard screenshot](dashboard_screenshot.png)

## Tools used

- Power BI Desktop
- DAX (see [`dax_measures.md`](dax_measures.md) for all measures and the
  reasoning behind each)
- Mock dataset generated in Python (`vuln_data.csv`, 220 records spanning
  Oct 2025–Aug 2026)

## Files

| File | Description |
|---|---|
| `vuln_data.csv` | Source dataset — vulnerability ID, severity, department, asset type, control mapping, discovery/remediation dates, SLA status |
| `dax_measures.md` | All DAX measures used, with explanations |
| `POWERBI_BUILD_GUIDE.md` | Step-by-step instructions to reproduce this dashboard from scratch |
| `security_compliance_dashboard.pbix` | The Power BI file itself |
| `dashboard_screenshot.png` | Static preview of the dashboard |

## Control framework reference

Each vulnerability severity tier is mapped to a corresponding NIST
Cybersecurity Framework 2.0 subcategory, reflecting how a GRC team would tie
operational vulnerability data back to a governance framework rather than
treating it as a pure IT ops metric.

## How to reproduce

See [`POWERBI_BUILD_GUIDE.md`](POWERBI_BUILD_GUIDE.md) for the full
step-by-step walkthrough (~30 minutes).
