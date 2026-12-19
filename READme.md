# Workforce & Personnel Cost Analytics

## Documentation

Interactive HR and Finance reporting project built with Power BI, Power Query and DAX. The project explores workforce trends, personnel costs and budget variances using synthetic data from a fictional international company.

## Live Demo

Not published yet. An interactive report link will be added when available.

## Used technologies

- Microsoft Power BI Desktop
- Power Query
- DAX
- CSV datasets

## Main functions

### Personnel Costs

- Actual personnel costs compared with budget.
- Cost variance calculations in EUR and percentages.
- Monthly actual vs. budget chart.
- Average monthly personnel cost per FTE.
- Detailed monthly cost table.

### Workforce Overview

- Month-end headcount and FTE.
- Hires and leavers by month.
- Monthly workforce trend charts.
- Monthly turnover rate.
- Detailed monthly workforce table.

### Navigation and filters

- Navigation between the two report pages.
- Site and department filters on both pages.
- Month selection for period analysis.

## Dataset

The dataset covers 2025 and includes 180 employees across three fictional sites: Budapest, Vienna and Prague.

| Table          | Description                                                   |
| -------------- | ------------------------------------------------------------- |
| Employees      | Employee details, employment dates and contracted FTE         |
| MonthlyActuals | Monthly headcount, FTE and personnel costs                    |
| Budget         | Monthly personnel cost and FTE budgets by site and department |
| Calendar       | Dates and reporting periods                                   |
| Sites          | Site filter values                                            |
| Departments    | Department filter values                                      |

All data is synthetic. Costs are expressed in EUR and represent total employer costs, not employee salaries.

## Key findings

Full-year results across all sites and departments:

- Actual personnel costs: **EUR 6,838,306.75**.
- Budgeted personnel costs: **EUR 6,870,503.00**.
- Cost variance: **EUR -32,196.25 (-0.47%)**.
- Headcount increased from **150 to 156 employees**.
- Year-end capacity: **148 FTE**.
- Annual hires: **30**; annual leavers: **24**.

## Metric definitions

- Closing headcount and FTE show the last selected month's closing workforce.
- Average monthly cost per FTE divides personnel costs by the sum of PayrollFTE for the selected months.
- Monthly turnover divides leavers by the average of opening and closing headcount. It is shown for individual months, with no annual total.
- Positive cost variance means actual costs exceeded the budget.

## Screenshots

### Personnel Costs

![Personnel Costs dashboard](assets/powerbi_project_screenshot.jpg)

### Workforce Overview

![Workforce Overview dashboard](assets/powerbi_project_screenshot_1.jpg)

## Author

[Portfolio](https://www.matyaselit.com/) | [GitHub](https://github.com/matyaselit07)
