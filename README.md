# Engineering Data Analysis & Excel Automation with Python

A portfolio repository demonstrating how Python can be applied to real engineering, construction, procurement, and project-control workflows.

The repository contains two practical projects:

1. **BOQ Cost Analysis**
2. **Wudayhi Electrical Material Tracking Analysis**

The projects use Python, Pandas, OpenPyXL, Jupyter Notebook, and Microsoft Excel to clean data, perform calculations, generate management summaries, automate reports, and create visual outputs.

---

## Projects at a Glance

| Project | Primary Objective | Main Output |
|---|---|---|
| BOQ Cost Analysis | Automate engineering BOQ costing and cost summaries | Structured Excel cost report |
| Wudayhi Material Tracking | Analyze procurement and material-delivery status | Material tracking and delivery report |

---

# 1. BOQ Cost Analysis Project

## Project Overview

The BOQ Cost Analysis project demonstrates how Python can be used to automate engineering cost calculations and generate structured Excel reports.

The workflow combines data analysis with engineering-commercial calculations to reduce repetitive spreadsheet work and improve consistency in cost reporting.

## Key Features

- BOQ data processing using Pandas
- Material cost calculations
- Labor cost calculations
- Testing and commissioning calculations
- Total cost calculation
- Category-wise cost summaries
- Automated Excel report generation
- Professional Excel formatting
- Bar chart generation
- Pie chart generation

## Costing Logic

The project applies structured cost components including:

- Material cost
- Labor cost
- Testing and commissioning
- Final calculated project cost

The notebook demonstrates how repetitive engineering-cost calculations can be handled programmatically rather than manually.

## Files

| File | Description |
|---|---|
| `01_boq_cost_analysis_project.ipynb` | Complete Jupyter Notebook containing the BOQ analysis workflow |
| `boq_cost_analysis_final_report.xlsx` | Final formatted Excel report containing calculations, summaries, and charts |

---

# 2. Wudayhi Electrical Material Tracking Analysis

## Project Overview

This project analyzes electrical-material procurement and delivery data from a real construction-project workflow.

The objective is to transform a raw Excel material-tracking file into structured information that can support procurement monitoring, material-delivery control, and project reporting.

## Analysis Workflow

The project performs the following steps:

1. Reads the original Excel material-tracking file
2. Cleans irregular Excel headers
3. Removes unnecessary columns
4. Standardizes column names
5. Converts quantity and price fields to numeric data
6. Calculates PO values
7. Calculates delivered material value
8. Calculates remaining material value
9. Calculates delivery percentage
10. Calculates balance percentage
11. Identifies high-value PO items
12. Generates management summaries
13. Exports results to Excel
14. Applies professional Excel formatting
15. Generates charts automatically

## Key Calculations

The analysis calculates:

- PO Amount
- Delivered Amount
- Balance Amount
- Delivery Percentage
- Balance Percentage

These calculations allow project teams to quickly identify outstanding material exposure and monitor procurement progress.

## Key Outputs

The generated Excel workbook contains:

- Cleaned Data
- Summary
- Delivery Status
- Top 10 PO Items
- Charts

## Files

| File | Description |
|---|---|
| `02_wudayhi_material_tracking_analysis.ipynb` | Complete Jupyter Notebook containing the material-tracking analysis |
| `wudayhi_electrical_material_analysis.xlsx` | Final formatted Excel analysis report |
| `README_Wudayhi_Material_Tracking.md` | Additional project-specific documentation |

---

## Business & Engineering Value

These projects demonstrate how Python can support engineering and project-management workflows by:

- Reducing repetitive Excel calculations
- Standardizing cost calculations
- Improving material-status visibility
- Automating reporting
- Identifying high-value procurement items
- Supporting faster management review
- Reducing manual spreadsheet-processing effort
- Creating repeatable analytical workflows

The same methods can be extended to procurement, cost control, project controls, construction management, logistics, and operational reporting.

---

## Technologies Used

- Python
- Pandas
- OpenPyXL
- Jupyter Notebook
- Microsoft Excel
- GitHub

---

## Skills Demonstrated

### Data Analysis

- Data cleaning
- Data type conversion
- DataFrame manipulation
- Calculated columns
- Aggregation
- Summary-table generation
- Ranking and filtering

### Excel Automation

- Reading Excel files with Python
- Writing multi-sheet reports
- Automated formatting
- Formula and value generation
- Chart creation
- Structured report generation

### Engineering Analytics

- BOQ cost analysis
- Material-cost calculations
- Procurement tracking
- Delivery-progress analysis
- Balance-value analysis
- Engineering reporting

---

## Repository Structure

```text
boq-cost-analysis-python/
│
├── 01_boq_cost_analysis_project.ipynb
├── 02_wudayhi_material_tracking_analysis.ipynb
├── boq_cost_analysis_final_report.xlsx
├── wudayhi_electrical_material_analysis.xlsx
├── README.md
└── README_Wudayhi_Material_Tracking.md
```

---

## Potential Extensions

The workflows can be extended to include:

- Vendor-wise procurement analysis
- Budget versus actual cost analysis
- Procurement-delay tracking
- Planned versus delivered quantities
- Material shortage forecasting
- Interactive dashboards
- Automated project-control reporting
- Predictive analytics for procurement delays
- Cost forecasting models

---

## Limitations

These projects are primarily designed to demonstrate practical Python-based engineering data analysis and Excel automation.

For production deployment, additional controls could include:

- Automated source-data validation
- Formal data-quality rules
- Exception handling
- Database integration
- Version-controlled source data
- Automated scheduled reporting
- User-access controls

---

## Author

**Raja Hassan**

Electrical Engineer transitioning into Data Science & AI, with an interest in applying Python, analytics, and machine learning to engineering and general business problems.

GitHub: [RajaHassan6](https://github.com/RajaHassan6)
