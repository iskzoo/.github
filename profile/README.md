<div align="center">

<img src="isk-logo.svg" alt="Integrated Services of Kalamazoo" width="360" />

# Software built at ISK

**The applications, data pipelines, and other repositories that support the staff and providers at Integrated Services of Kalamazoo.**

[![Website](https://img.shields.io/badge/iskzoo.org-2E55A5)](https://iskzoo.org) [![Location](https://img.shields.io/badge/Kalamazoo%2C%20MI-2E55A5)](#) [![Contact](https://img.shields.io/badge/contact-AThomas%40iskzoo.org-5AB65F)](mailto:AThomas@iskzoo.org)

</div>

---

## About

Integrated Services of Kalamazoo is the community mental health services program for Kalamazoo County, Michigan, and a Certified Community Behavioral Health Clinic. For more than 30 years ISK has provided programs for youth, families, and adults living with mental health conditions, developmental disabilities, and substance use disorders.

This organization holds the code behind the agency's internal software. A small software development team inside ISK's IT department designs, builds, deploys, and hosts the applications and data pipelines that staff and contracted providers use every day, on infrastructure ISK operates. Each project starts with a scoped request and an app owner, moves through requirements, code review, automated testing, and user acceptance, and runs in production on ISK's own servers. The repositories are private because they are internal systems. This page is the public summary.

## What runs here

| Product | What it does |
|---|---|
| **Lantern** | Runs the Quality Monitoring Review (QMR), ISK's annual audit of its contracted providers, and the Quarterly Record Review (QRR) of ISK's own programs: schedules, notices, scored review tools, findings and plans of correction, and the assembled reports |
| **Finance Requests** | Purchase requests for every ISK employee: a submission wizard, multi-tier approvals, receipt reconciliation, and an archival PDF of each request |
| **Ledger** | The Office of Recipient Rights registry of substantiated allegations, with every change audited, and next the ORR Review workspace for site visits, plans of correction, and staff training follow-up |
| **Ideas** | A quality improvement portal where staff submit and vote on suggestions and reviewers triage them |
| **Harbormaster** | A read-only portal where developers see container health, logs, usage, and the running version of the apps assigned to them, without production deploy access |
| **Vista** | In progress. Targeted utilization review: the review episodes for targeted clients, their follow-ups and appeals, and the data behind them |
| **Relay** | In progress. Employee change requests such as new hires, role changes, and terminations that fan out into tasks for HR, IT, Finance, and Security, with fulfillment tracked to completion |
| **Custom data pipelines** | Scheduled jobs, each in its own container: court and jail CSVs, CCBHC workbooks, vendor system exports, and Power BI tenant metadata into SQL Server, a payroll integration between two HR platforms, SQL Agent monitoring with alerts, and an appointment-to-Outlook calendar sync |

## ISK naming conventions

| Prefix | Holds |
|---|---|
| `app__` | A web application |
| `py__` | A scheduled pipeline or tool |
| `BI__` | Power BI files |
| `isk-` | A shared library used across projects |
| `infra__` | Hosting and infrastructure configuration |
| `ISKDW__` | SQL Server database objects, one repository per database |
| `docs__` | Documentation, standards, and other written material |

## Improving Outcomes, Winter 2026

ISK is leading three sessions at the CMHA Improving Outcomes conference on Thursday, November 5, 2026, in Ypsilanti.

| Session | Presenters | Time |
|---|---|---|
| **CCBHC QBP Success: A Monthly Approach to Tracking and Improving Your Scores** | [Warwick Barlow](https://github.com/WBarlowISK) | 10:30 AM |
| **Build, Deploy, Host: Internal Software Development at a CMHSP** | [Tony Thomas](https://github.com/tthomas-ISK) | 2:00 PM |
| **AI In Action: Prompting, Productivity and Real-World Organizational Use Cases** | [Warwick Barlow](https://github.com/WBarlowISK) and [Tony Thomas](https://github.com/tthomas-ISK) | 3:15 PM |

Session details and resources are on the presenters' profiles.

## Contact

Questions about any of this, or about building software in-house at an agency like ours, are welcome. Tony Thomas, Senior Manager, Software Development & Standards: AThomas@iskzoo.org.
