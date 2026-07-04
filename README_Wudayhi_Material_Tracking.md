# Wudayhi Electrical Material Tracking Analysis

## Project Overview

This project analyzes real electrical material tracking data from the Wudayhi project using Python, pandas, openpyxl, Jupyter Notebook, and Microsoft Excel.

The objective is to clean a messy Excel material tracking file, calculate material value summaries, identify high-value PO items, and generate a formatted Excel report with charts.

## Tools Used

- Python
- pandas
- openpyxl
- Jupyter Notebook
- Microsoft Excel

## Project Features

- Reads a real Excel file from a local project folder
- Cleans messy Excel headers
- Removes unused columns
- Renames columns for analysis
- Converts quantity and price columns into numeric format
- Calculates PO amount
- Calculates delivered amount
- Calculates balance amount
- Calculates delivery percentage
- Calculates balance percentage
- Identifies top 10 highest-value PO items
- Exports cleaned data and summaries to Excel
- Creates Excel charts using Python
- Formats Excel report professionally

## Files Included

| File Name | Description |
|---|---|
| 02_wudayhi_material_tracking_analysis.ipynb | Main Jupyter Notebook containing the analysis code |
| wudayhi_electrical_material_analysis.xlsx | Final formatted Excel report with cleaned data, summaries, and charts |
| README_Wudayhi_Material_Tracking.md | Project documentation |

## Workflow

1. Read the real Excel material tracking file.
2. Load the Electrical sheet.
3. Remove extra header rows.
4. Select useful columns.
5. Rename columns.
6. Convert numeric columns.
7. Calculate PO amount, delivered amount, and balance amount.
8. Create summary tables.
9. Identify top 10 highest-value PO items.
10. Export analysis to Excel.
11. Format Excel sheets.
12. Create Excel charts.

## Key Outputs

The final Excel report contains:

- Cleaned Data
- Summary
- Delivery Status
- Top 10 PO Items
- Charts

## Skills Demonstrated

- Real Excel file reading
- Data cleaning
- pandas DataFrame handling
- Numeric conversion
- Calculated columns
- Summary table creation
- Excel automation
- Excel chart creation
- Basic data analysis reporting

## Future Improvements

This project can be expanded by:

- Adding category-wise analysis
- Adding vendor-wise delivery analysis
- Adding item count delivered vs pending
- Adding procurement delay tracking
- Adding dashboard reporting in Power BI
- Applying machine learning for material delay prediction

## Conclusion

This project demonstrates how Python can be used to automate electrical material tracking analysis. The workflow can be applied to construction, procurement, project control, and material management reporting.