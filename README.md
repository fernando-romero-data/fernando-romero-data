# Fernando Romero

### Revenue & Operations Analytics | SQL + Python

Building operational and revenue analytics systems using SQL, Python, pandas, DuckDB, and Tableau.

Focused on:

* Revenue optimization
* Forecasting
* Operational analytics
* Business intelligence
* Marketplace and restaurant analytics

---

## Restaurant analytics workflow

These are two independent datasets. I use the same preparation and analysis method for each project; the dashed step is planned work.

```mermaid
flowchart TB
    PH["Pizza House<br/>POS + customer / SMS exports"]
    RO["Revenue Optimization<br/>Separate 22,156-order dataset"]
    B["Same steps, run separately<br/>Clean + validate each dataset"]
    PA["Pizza House analysis<br/>Sales · segments · geography"]
    RA["Revenue analysis<br/>AOV · menu mix · peak demand"]
    PD["Tableau dashboards<br/>Customer outreach insights"]
    RD["Tableau dashboard<br/>Owner playbook"]
    N["Planned next<br/>Automate refresh · pilot · measure"]

    PH --> B
    RO --> B
    B --> PA & RA
    PA --> PD
    RA --> RD
    PD & RD -. Planned .-> N

    classDef source fill:#E8EFF8,stroke:#7397BA,color:#0B2135,stroke-width:2px,font-weight:700;
    classDef process fill:#E4F3EF,stroke:#59998F,color:#0B2827,stroke-width:2px,font-weight:700;
    classDef analysis fill:#EEEAF8,stroke:#9583BE,color:#231B44,stroke-width:2px,font-weight:700;
    classDef output fill:#D9E9EF,stroke:#538CA1,color:#0B2135,stroke-width:2px,font-weight:700;
    classDef future fill:#F5F1E8,stroke:#A2764D,color:#3B2614,stroke-width:2px,stroke-dasharray:6 4,font-weight:700;

    class PH,RO source;
    class B process;
    class PA,RA analysis;
    class PD,RD output;
    class N future;
```

---

# 🚀 Featured Projects

## 🍽️ Restaurant Revenue Optimization System

End-to-end analytics system focused on:

* Revenue optimization
* Forecasting
* AOV analysis
* Operational planning
* Business intelligence reporting

**Tech Stack:**
SQL • Python • pandas • DuckDB • Tableau

🔗 Repository:
https://github.com/fernando-romero-data/restaurant-revenue-optimization-analysis

---

## 🍕 Pizza House Revenue Analytics System

Operational restaurant analytics platform analyzing:

* Demand forecasting
* Order segmentation
* Staffing optimization
* Revenue trends
* Menu performance
* Operational bottlenecks

**Tech Stack:**
SQL • Python • pandas • DuckDB • Tableau

🔗 Repository:
https://github.com/fernando-romero-data/pizza-house-sales-analysis

---

# 🛠️ Technical Stack

* SQL
* Python
* pandas
* DuckDB
* Tableau
* Jupyter Notebook
* Data Visualization
* Forecasting
* Business Intelligence
* Operational Analytics

---

# 📈 Current Focus

Currently focused on:

* Operational analytics systems
* Revenue optimization workflows
* Forecasting models
* Business intelligence reporting
* Marketplace and SMB analytics

---

# 🌎 Connect

* LinkedIn:
  https://www.linkedin.com/in/fernando-romero-data/
