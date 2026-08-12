# Regional Economic Development & Innovation Advisory Framework

An end-to-end business intelligence and process optimization framework designed for regional economic development agencies. This project demonstrates how to transition from legacy spreadsheet tracking to a robust, normalized relational database architecture (3NF) integrated with an automated Power BI executive dashboard.

> **Disclaimer:** All company names, metrics, profiles, and geographic details within this project are fictional and were created solely for skill demonstration and portfolio presentation.

---

## Executive Summary

Economic development organizations coordinate business advisory, technology hub initiatives (e.g., DigitalHub, TechHub North), and grant funding programs. Managing these operations through unstandardized spreadsheets often causes data fragmentation, delayed grant processing times, and poor strategic visibility.

This framework resolves those challenges by providing:

1. **Normalized Data Architecture:** 3rd Normal Form (3NF) MS Access database structure following ISO/IEC 25012 data quality standards.
2. **Automated ETL Pipelines:** Process workflows for cleaning, joining, and calculating operational KPIs (e.g., application lead times).
3. **Interactive Power BI Dashboard:** An executive cockpit delivering real-time insights into regional funding allocations, lead-time bottlenecks, and sectoral distribution.

---

## System Architecture & Data Flow

```text
[ Raw Excel Data ] ──> [ MS Access Relational DB (3NF) ] ──> [ Power BI Data Model ] ──> [ Executive Dashboard ]
   • Companies            • Relational Tables                   • Calculated Metrics         • Funding Allocations
   • Grant Projects       • Foreign Keys & Constraints          • Lead-Time Analytics        • Regional Hotspots

```

---

## Repository Contents

| Directory / File | Description |
| --- | --- |
| `database/NordaDev_Regional_Development.accdb` | Relational database containing enterprise profiles, project details, and relational joins. |
| `dashboard/powerBI.pbix` | Interactive Power BI report with operational dashboards and DAX metrics. |
| `data/tbl_Unternehmen.xlsx` | Master table for enterprise metadata (Company Name, Industry, District). |
| `data/tbl_Beratungsprojekte.xlsx` | Advisory project table (Department, Application Date, Approval Date, Funding Amount). |
| `data/qry_Project_LeadTimes.xlsx` | Exported query containing calculated processing lead times in days. |
| `docs/` | Technical documentation, screenshots, and full project specification report. |

---

## Key Features & Business Metrics

* **Grant Allocation Tracking:** Tracks total grant funds distributed across departments (`TechHub North`, `DigitalHub.ND`, `Innovation Funding`).
* **Lead Time Analytics:** Measures days elapsed between application (`Antragsdatum`) and approval (`Bewilligungsdatum`) to detect workflow bottlenecks.
* **Geographic & Industry Segmentation:** Evaluates regional economic impact across districts (`Aura Haven`, `West Bay`) and business sectors (`Green Tech`, `Digital`).

---

## How to Explore This Project

### Prerequisites

* **Microsoft Power BI Desktop** (to open `.pbix`)
* **Microsoft Access** (to view or modify `.accdb`)
* **Microsoft Excel** (for raw dataset inspection)

### Steps

1. Clone this repository:
```bash
git clone https://github.com/amidsheikhi/regional-econdev-analytics-framework.git

```


2. Open `dashboard/powerBI.pbix` in Power BI Desktop to interact with the visualizations.
3. Open `database/NordaDev_Regional_Development.accdb` in MS Access to inspect table relationships and queries.

---

## Author & Contact

**Amid Sheikhi**

* **LinkedIn:** [linkedin.com/in/amidsheikhi](https://www.google.com/search?q=https://linkedin.com/in/amidsheikhi)
* **GitHub:** [github.com/amidsheikhi](https://www.google.com/search?q=https://github.com/amidsheikhi)
* **Email:** amidsheikhi88@gmail.com
