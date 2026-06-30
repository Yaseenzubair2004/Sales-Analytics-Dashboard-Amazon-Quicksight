# Sales-Analytics-Dashboard-Amazon-Quicksight
Interactive multi-tab sales analytics dashboard built with— global and tab-specific filter sync, KPI tracking, sortable tabulation, and paginated line-listing on 700+ synthetic transactions.

# 📊 Sales Analytics Dashboard

An interactive, multi-tab sales analytics dashboard built to explore how filter architecture should work in real BI tools — some filters need to apply globally, others should stay scoped to a single view.



---

## Why I Built This

Most portfolio dashboards are a single page of charts. I wanted to solve a harder, more realistic problem: **how do you design filter state across multiple views without confusing the user?**

In real BI tools (Power BI, Tableau, QuickSight), this is a deliberate design decision — not every filter belongs on every page. So I built a 3-tab analytics app that handles both:

- **Global filters** (Year, Region, Category) — sync across all 3 tabs
- **Tab-specific filters** (Sub-Category, Ship Mode, Profit/Loss, Search) — scoped to a single tab only

This mirrors how analysts actually structure dashboards for stakeholders who need both a high-level overview and the ability to drill into specifics.

---

## Features

### 📈 Overview & Charts
- 4 live KPI cards — Total Sales, Profit, Orders, Profit Margin
- Monthly Sales vs Profit trend (line chart)
- Sales by Region (bar chart)
- Category split (donut chart)
- Top 8 Sub-Categories ranked by sales
- Quarterly performance comparison across 4 years

### 📋 Tabulation
- Category × Sub-Category summary matrix
- Sortable by Orders, Sales, Profit, or Margin
- Inline performance bars with conditional coloring (red for loss-making lines)
- Tab-only filter: Sub-Category

### 🔍 Line Listing
- Full transaction-level table (700+ records)
- Paginated (12 rows/page) for performance
- Tab-only filters: Ship Mode, Profit/Loss toggle
- Live search by Order ID or Customer name

### Cross-Cutting
- All 3 tabs respond instantly to global filter changes
- Reset-all control to clear every filter in one click
- Fully responsive layout, dark theme with semantic color coding (green = profit, red = loss)

---


---

## Skills Demonstrated

- **Data analysis fundamentals** — KPI design, profit margin calculation, trend analysis, top-N ranking
- **Filter/state architecture** — distinguishing global vs. scoped filter state, a core BI design pattern
- **Data visualization** — choosing the right chart type per question (trend → line, comparison → bar, share → donut, ranking → horizontal bar)

---


---

## What I'd Build Next

- Connect to a live dataset via a CSV upload feature instead of synthetic data
- Add export-to-PDF / export-to-CSV for filtered views
- Migrate state management to handle URL-based filter sharing (so a filtered view can be sent as a link)

---

## Contact

**Yaseen Zubair** — Data Analyst
📧 Yaseenbinzubair2004@gmail.com · 🔗(https://www.linkedin.com/me?trk=p_mwlite_feed-secondary_nav) · 
💻 [GitHub](https://github.com/Yaseenzubair2004)

*Open to Data Analyst / Business Analyst roles in Delhi NCR.*
