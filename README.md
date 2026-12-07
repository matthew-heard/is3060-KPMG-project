# Wasatch Outfitters Collective | Financial Analytics & Decision Support

**IS 3060 — KPMG Consulting Project | Group 13 | Track E: Finance**

University of Utah • David Eccles School of Business • Fall 2026

## Team members

Matthew Heard · Mason Hainey · Mason Nollette · Ciara Montoya · Jack Dragovich

## Final executive presentation

[**Download the final PowerPoint presentation**](./WOC_Final_Presentation_Screenshot_Only.pptx)

The 12-slide presentation integrates screenshots from all five required labs, financial findings, proposed information systems, governance controls, and an implementation roadmap. All presentation evidence is embedded in the slides; no external applications or live demonstrations are needed to present it.

## Consulting question

How should Wasatch Outfitters Collective (WOC) use financial data and decision support systems to evaluate capital investments and improve location-specific investment decisions?

## Executive summary

WOC needs a consistent approach to evaluating capital investments across Downtown Salt Lake City, Sandy, and Park City. We recommend centralizing asset-level financial and operational information, standardizing preliminary investment screening, and introducing location-specific dashboards and a structured investment approval workflow. Financial managers should validate assumptions and retain final approval authority. New technologies should be piloted against measurable business objectives before wider adoption.

## Financial analytics

Analysis of the 400 investment records in the supplied dataset identifies materially different historical results across locations and asset types:

| Finding | Historical result |
| --- | ---: |
| Average ROI — Park City high-end skis | 75.2% |
| Average ROI — Downtown SLC e-bikes | 35.9% |
| Aggregate investment net profit — Park City | $55,651 |
| Aggregate investment net profit — Downtown SLC | -$255,613 |
| Aggregate investment net profit — Sandy | -$492,724 |

These results support location-specific investment screening, not guaranteed future returns. Average ROI is the arithmetic mean of record-level ROI percentages; aggregate investment net profit is not company-wide net income.

[Original WOC financial dataset (CSV)](./woc_track_e_finance.csv)

## Repository guide

| Required lab | Primary deliverables | Application to WOC |
| --- | --- | --- |
| Lab 2 — Tableau | [Packaged workbook](./Part2_WOC_Dashboard.twbx) · [Report](./Lab2_Report.docx) | Evaluate historical financial performance by asset and location. |
| Lab 3 — Mobile application | [Thunkable link](./Thunkable_Link.md) · [Consulting memo](./Consulting_Memo.md) | Standardize preliminary ROI screening. |
| Lab 7 — Web application | [Version 1](./index_v1.html) · [Version 2](./index_v2.html) · [Version 3](./index_v3.html) · [Report and prompting evidence](./Lab7_Report.docx) | Model an investment request and approval portal. |
| Lab 8 — AI assistant | [Report and testing evidence](./Lab8_Report.docx) | Model governed AI-assisted financial reporting. |
| Lab 10 — AI and outsourcing | [Executive proposal](./Lab10_Report.docx) | Evaluate technology feasibility, costs, sourcing and risk. |

## Supporting screenshots

### Lab 2 — Tableau financial dashboard

[Average ROI](./01_Average_ROI.png) · [Initial cost versus net profit](./02_Cost_vs_Profit.png) · [Revenue versus maintenance cost](./03_Revenue_vs_Maintenance.png) · [Combined dashboard](./04_Combined_Dashboard.png)

### Lab 3 — WOC capital investment calculator

[Calculator input](./01_Calculator_Input.png) · [Investment results](./02_Investment_Results.png) · [Calculator logic](./03_Calculator_Blocks.png) · [Results logic](./04_Results_Blocks.png)

The prototype illustrates preliminary investment screening. Its simplified ROI example uses $20,000 in initial cost and $30,000 in estimated revenue to produce 50%, before maintenance and other operating costs.

### Lab 7 — Northstar Research web application

[As-is process](./Draft_1_As_Is.png) · [Improved process](./Draft_2_Improved.png) · [Innovative process](./Draft_3_Innovative.png)

The three versions demonstrate a progression from manual requests to standardized intake, status tracking, workload dashboards and prioritized work queues. A comparable portal could be tailored to WOC's capital investment approval process.

### Lab 8 — Nike AI social media assistant

[Project setup](./01_Project_Setup.png) · [Instructions 1](./02_Instructions_Part_1.png) · [Instructions 2](./03_Instructions_Part_2.png) · [Knowledge base](./04_Knowledge_Base.png)

Test examples: [Instagram](./05_Instagram.png) · [LinkedIn](./06_LinkedIn.png) · [Facebook](./07_Facebook.png) · [X](./08_X.png)

WOC could adapt the assistant's structured inputs, reusable instructions and human-review workflow to draft financial summaries using verified data.

### Lab 10 — Decathlon AI proof of concept and outsourcing

[Trained model](./01_Trained_Model.png) · [Footwear test](./02_Footwear_Test.png) · [Initial ball test](./03_Initial_Ball_Test.png) · [Outsourcing candidate 1](./04_Outsourcing_Candidate_1.png) · [Outsourcing candidate 2](./05_Outsourcing_Candidate_2.png)

The case illustrates how to assess technology investments through prototype testing, data quality, implementation budgets, staffing decisions and measurable pilot criteria. Its financial estimates are illustrative Decathlon scenarios rather than WOC forecasts.

## Proposed implementation

- **First 30 days:** Finance leadership standardizes investment data definitions, reporting metrics and screening requirements.
- **60–90 days:** Pilot dashboards and the investment request workflow with store managers; validate data and track adoption.
- **6–12 months:** Expand validated tools across locations, evaluate actual versus projected returns, and introduce supervised AI reporting where justified.

Access controls, data validation, audit trails and human approval should be incorporated throughout implementation.

## Project scope

This repository contains academic consulting work and proof-of-concept prototypes. Northstar Research, Nike and Decathlon are separate lab examples used to illustrate potential applications for WOC; they are not deployed WOC systems. The proposed WOC solution is a recommendation for future implementation.
