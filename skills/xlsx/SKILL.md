---
name: xlsx
description: Create and edit Excel (.xlsx) spreadsheets with formulas, charts, data analysis, pivot tables, conditional formatting, and multiple worksheets. Use when users need to work with spreadsheet data — creating reports, analyzing data, building financial models, generating charts from data, or formatting Excel files.
---

# XLSX Skill

Create and manipulate Excel spreadsheets with formulas, formatting, and data analysis.

## Capabilities

### Spreadsheet Creation
- Create new workbooks with multiple sheets
- Add and name worksheets
- Set column widths and row heights
- Freeze panes and split windows
- Add print settings (margins, orientation, headers/footers)

### Data Entry
- Write text, numbers, dates, and formulas
- Auto-fill series and patterns
- Data validation (dropdowns, ranges)
- Named ranges
- Hyperlinks within cells

### Formulas & Functions
- Math: SUM, AVERAGE, COUNT, MIN, MAX
- Logical: IF, AND, OR, NOT, IFERROR
- Lookup: VLOOKUP, HLOOKUP, XLOOKUP, INDEX/MATCH
- Text: CONCATENATE, LEFT, RIGHT, MID, TEXT
- Date: TODAY, DATE, DATEDIF, EOMONTH
- Array formulas and dynamic arrays

### Formatting
- Cell formatting: number, currency, percentage, date
- Font styles: bold, italic, color, size
- Cell colors and borders
- Conditional formatting (color scales, data bars, icon sets)
- Cell merging and alignment

### Charts
- Column, bar, line, pie, area charts
- Scatter and bubble charts
- Combo charts
- Chart titles, legends, axis labels
- Chart styling and colors

### Data Analysis
- Sort and filter data
- Pivot tables
- Data tables (what-if analysis)
- Subtotals and grouping
- Remove duplicates

## Dependencies

Uses Python `openpyxl` library:
```bash
pip install openpyxl
```

## Common Tasks

### Create a workbook
```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment

wb = Workbook()
ws = wb.active
ws.title = "Sales Report"

# Headers
headers = ["Date", "Product", "Revenue", "Cost", "Profit"]
for col, header in enumerate(headers, 1):
    cell = ws.cell(row=1, column=col, value=header)
    cell.font = Font(bold=True, color="FFFFFF")
    cell.fill = PatternFill(start_color="4472C4", fill_type="solid")

# Data with formula
data = [["2024-01", "Widget A", 1000, 600],
        ["2024-01", "Widget B", 1500, 900]]
for i, row in enumerate(data, 2):
    ws.cell(row=i, column=1, value=row[0])
    ws.cell(row=i, column=2, value=row[1])
    ws.cell(row=i, column=3, value=row[2])
    ws.cell(row=i, column=4, value=row[3])
    ws.cell(row=i, column=5, value=f"=C{i}-D{i}")  # Profit formula

wb.save('report.xlsx')
```

### Add conditional formatting
```python
from openpyxl.formatting.rule import ColorScaleRule

ws.conditional_formatting.add(
    'E2:E100',
    ColorScaleRule(start_type='min', start_color='FF4444',
                   mid_type='percentile', mid_value=50, mid_color='FFFF44',
                   end_type='max', end_color='44FF44')
)
```

### Create a chart
```python
from openpyxl.chart import BarChart, Reference

chart = BarChart()
chart.title = "Revenue by Product"
data_ref = Reference(ws, min_col=3, min_row=1, max_row=10, max_col=3)
chart.add_data(data_ref, titles_from_data=True)
ws.add_chart(chart, "G2")
```

## Best Practices

1. **Use named ranges**: Makes formulas readable
2. **Separate data and presentation**: Raw data on one sheet, reports on another
3. **Protect formulas**: Lock cells with formulas to prevent overwrites
4. **Document calculations**: Add comments explaining complex formulas
5. **Test edge cases**: Zero values, negative numbers, empty cells
