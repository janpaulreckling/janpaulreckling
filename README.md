<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/banner-dark.svg">
  <img alt="Jan Paul Reckling, Data & Business Systems Analyst in New York. I turn CRM, ERP, payment and product data into decisions you can check." src="img/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://janpaulreckling.github.io"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/janpaulreckling/"><b>LinkedIn</b></a> ·
  <a href="mailto:hh64yn6pf2@privaterelay.appleid.com"><b>hh64yn6pf2@privaterelay.appleid.com</b></a>
</p>

My portfolio follows one fictional company, **Northwind Outfitters**, an outdoor retailer, from deal approval to cash in the bank. Those projects run against real systems: a Salesforce org, an ERP, and payment and bank test data. A deal desk tool checks the discount before signature, another project moves to product analytics on synthetic data, and a SQL case study applies the same idea to subscription retention. Every result below is measured on the project's own data.

<table>
  <tr>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/order-to-cash-sync"><img src="img/o2c.png" width="100%" alt="Order-to-cash dashboard"></a>
      <h3>order-to-cash-sync</h3>
      <i>Where do orders get stuck between deal and cash?</i>
      <p>Syncs won Salesforce deals into the ERP and writes invoice and payment status back.</p>
      <p><b>137</b> deals synced, <b>0</b> duplicate orders</p>
      <a href="https://janpaulreckling.github.io/order-to-cash-sync/dashboard/">Live dashboard</a> · <a href="https://github.com/janpaulreckling/order-to-cash-sync">Code</a>
    </td>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/dealdesk-ai-workbench"><img src="img/dealdesk.png" width="100%" alt="DealDesk try-it view with metric cards and concession waterfall"></a>
      <h3>dealdesk-ai-workbench</h3>
      <i>What does a 15% deal really cost?</i>
      <p>Reconciles order forms against the CRM, catches hidden free months and routes Finance and Legal approvals.</p>
      <p><b>36.25%</b> effective discount behind a 15% headline (synthetic data)</p>
      <a href="https://janpaulreckling-dealdesk-ai-workbench-app-ybhmeu.streamlit.app/">Live app</a> · <a href="https://janpaulreckling.github.io/dealdesk-ai-workbench/">Live preview</a> · <a href="https://github.com/janpaulreckling/dealdesk-ai-workbench">Code</a>
    </td>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/cash-reconciliation-engine"><img src="img/recon.png" width="100%" alt="Cash reconciliation app"></a>
      <h3>cash-reconciliation-engine</h3>
      <i>Does every payment tie out to an invoice?</i>
      <p>Matches Stripe and bank payments to ERP invoices and shows Accounting only the exceptions.</p>
      <p><b>76%</b> matched automatically, <b>0</b> wrong matches</p>
      <a href="https://northwind-cash-recon.streamlit.app">Live app</a> · <a href="https://github.com/janpaulreckling/cash-reconciliation-engine">Code</a>
    </td>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/flowpilot"><img src="img/flowpilot.png" width="100%" alt="FlowPilot decision center"></a>
      <h3>FlowPilot</h3>
      <i>Why did activation drop, and should we ship?</i>
      <p>Detects metric drops, explains them with checkable evidence and judges A/B tests.</p>
      <p><b>3 of 3</b> injected problems found, <b>4 of 4</b> test verdicts right (synthetic data)</p>
      <a href="https://janpaulreckling.github.io/flowpilot/">Live demo</a> · <a href="https://janpaulreckling.github.io/flowpilot/case-study/">Case study</a> · <a href="https://github.com/janpaulreckling/flowpilot">Code</a>
    </td>
  </tr>
  <tr>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/tableau-design-builder"><img src="img/tableau-design-builder.png" width="100%" alt="P&amp;L margin review workbook in Tableau Desktop"></a>
      <h3>tableau-design-builder</h3>
      <i>Can an executive see where the margin goes without building the dashboard by hand?</i>
      <p>Turns a validated business CSV into a ready-to-open Tableau workbook: template match, data checks, KPI cards and filter actions.</p>
      <p><b>8</b> templates, up to <b>4</b> KPI cards and <b>3</b> views per dashboard, <b>416</b> automated tests</p>
      <p><b>Verified in Tableau Desktop 2026.2</b> (P&amp;L template, checked by the product owner). Revenue <b>$47.54M</b>, gross margin <b>42.8%</b>, recomputed independently in SQLite (synthetic data).</p>
      <a href="https://github.com/janpaulreckling/tableau-design-builder/blob/main/docs/SHOWCASE.md">Showcase</a> · <a href="https://github.com/janpaulreckling/tableau-design-builder">Code</a>
    </td>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/sql-revenue-retention"><img src="img/sql-retention.png" width="100%" alt="Retention and revenue leakage dashboard"></a>
      <h3>sql-revenue-retention</h3>
      <i>Where does a subscription business lose revenue?</i>
      <p>Cohort retention, churn drivers and revenue leakage in pure SQL (DuckDB), with an interactive dashboard and your-own-data mode.</p>
      <p><b>6 SQL modules, 18 automated validation checks, interactive HTML simulator, and <code>--data-dir</code> custom CSV mode.</b></p>
      <p><b>8.3%</b> of FY2025 list revenue leaks, about <b>$148K</b> a year recoverable (synthetic data)</p>
      <a href="https://janpaulreckling.github.io/sql-revenue-retention/">Live dashboard</a> · <a href="https://github.com/janpaulreckling/sql-revenue-retention/blob/main/reports/executive_summary.md">Executive Summary</a> · <a href="https://github.com/janpaulreckling/sql-revenue-retention">Code</a>
    </td>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/ai-product-feedback-engine"><img src="img/ai-feedback-engine.png" width="100%" alt="AI product feedback triage and priority simulator dashboard"></a>
      <h3>ai-product-feedback-engine</h3>
      <i>Which customer complaint is costing the most ARR, and would a different priority weight change the roadmap?</i>
      <p>LLM triage of tickets, reviews, NPS and exit surveys, checked against a gold-standard set, then joined to product events and subscriptions in DuckDB to rank issues by ARR at risk.</p>
      <p><b>404</b> feedback items triaged into <b>12</b> ranked issues, <b>44</b> automated tests, and a live priority-weight simulator (synthetic data)</p>
      <p>Top issue by score: double charge, <b>$8,484</b> ARR impact. Measured with the keyword-rule baseline; live LLM metrics are not yet reported.</p>
      <a href="https://janpaulreckling.github.io/ai-product-feedback-engine/">Live Dashboard</a> · <a href="https://github.com/janpaulreckling/ai-product-feedback-engine">Code</a>
    </td>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/ai-intake-automation"><img src="img/ai-intake.png" width="100%" alt="AI intake and 3-way match demo overview"></a>
      <h3>ai-intake-automation</h3>
      <i>Does this invoice actually match the PO and receipt?</i>
      <p>Reads vendor invoices into structured fields, runs a deterministic 3-way match against the PO and goods receipt, and sends every exception to review with a root-cause code.</p>
      <p><b>10/10</b> live Gemini extractions, decisions match the offline reference, <b>110</b> passing tests (synthetic data)</p>
      <a href="https://janpaulreckling.github.io/ai-intake-automation/">Live demo</a> · <a href="https://github.com/janpaulreckling/ai-intake-automation">Code</a>
    </td>
  </tr>
  <tr>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/strata-report-qa"><img src="img/strata-report-qa.png" width="100%" alt="Campaign report QA: claims checked against recomputed metrics"></a>
      <h3>strata-report-qa</h3>
      <i>Is the AI-drafted client report actually right?</i>
      <p>Deterministic checks recompute every metric in an AI-drafted weekly client report and classify each claim as supported, contradicted, or needs human review. The corrected draft stays behind a human approval gate.</p>
      <p><b>6 of 6</b> planted errors caught, <b>0</b> false positives in a live Gemini run (3 synthetic clients), <b>77</b> offline tests in CI</p>
      <a href="https://github.com/janpaulreckling/strata-report-qa">Code</a> · <a href="https://janpaulreckling.github.io/summary/strata-report-qa.html">Executive summary</a>
    </td>
    <td width="25%" valign="top">
      <a href="https://github.com/janpaulreckling/franchise-campaign-auditor"><img src="img/franchise-campaign-auditor.png" width="100%" alt="Franchise Campaign Auditor dashboard in light mode: KPI cards, takeaway and audit flags"></a>
      <h3>franchise-campaign-auditor</h3>
      <i>Which franchise location is quietly burning budget or losing its call tracking?</i>
      <p>Audits per-location paid media across three franchise brands: budget pacing, call tracking, UTM tags, geo radius and week-over-week anomalies, with a Streamlit dashboard and an Excel tracker.</p>
      <p><b>12</b> of 12 planted issues found, <b>0</b> false positives across 3 brands and 45 locations (synthetic data)</p>
      <a href="https://gridscale-franchise-auditor.streamlit.app/">Live dashboard</a> · <a href="https://github.com/janpaulreckling/franchise-campaign-auditor#executive-summary">Executive summary</a> · <a href="https://github.com/janpaulreckling/franchise-campaign-auditor">Code</a>
    </td>
    <td width="25%" valign="top"></td>
    <td width="25%" valign="top"></td>
  </tr>
</table>

### Where to start

- **1 minute:** the [portfolio site](https://janpaulreckling.github.io)
- **2 minutes:** the [FlowPilot case study](https://janpaulreckling.github.io/flowpilot/case-study/)
- **5 minutes:** click through the [dashboard](https://janpaulreckling.github.io/order-to-cash-sync/dashboard/), the [reconciliation app](https://northwind-cash-recon.streamlit.app) and the [FlowPilot demo](https://janpaulreckling.github.io/flowpilot/)

### About me

M.S. Information Systems (Data Analytics) at Baruch College, CUNY, May 2027. Before that: payments analytics at Flatpay, business systems at Gistable, accounting and controlling at DHL.

**Tools:** SQL · Python · dbt · DuckDB · Tableau · Power BI · Salesforce · NetSuite · Odoo · GitHub Actions
