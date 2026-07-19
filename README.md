# Hospital Equipment Utilization & Downtime Cost Analysis (Excel)

## Overview

Medical device companies like GE HealthCare depend not just on selling and
maintaining equipment, but on that equipment actually being used efficiently
once it's installed. Underutilized equipment represents lost value for both
the hospital and the manufacturer, while high downtime directly costs money
in lost operating hours. This project analyzes equipment usage and downtime
data across a simulated hospital network to identify where utilization falls
short of target, and where downtime is costing the most.

## Data

Simulated dataset of 100 equipment records across 5 hospital locations and
8 equipment types (MRI, CT Scanner, X-Ray, Ultrasound, Patient Monitor,
Mammography, PET-CT, ECG Machine), including daily usage hours, daily
downtime hours, and cost per downtime hour. A separate lookup table defines
a standard utilization target (%) for each equipment type.

Note: this data was generated to reflect realistic ranges and equipment
types found in real hospital operations, not sourced from an actual
hospital or company.

## Process

**1. Data structuring**
Converted the raw data into a proper Excel Table, so formulas apply
automatically across all rows and update if the data changes.

**2. Calculated columns**
- `Utilization %` — usage hours as a share of a 20-hour operating day
- `Downtime Cost (Daily $)` — downtime hours multiplied by cost per downtime
  hour
- `Target Utilization` — pulled per equipment type using XLOOKUP against the
  lookup table
- `Utilization Gap` — the difference between actual and target utilization,
  to flag equipment running below expectation

**3. Conditional formatting**
Applied a color scale to utilization percentages and highlight rules to
flag high downtime hours and negative utilization gaps, so problem areas
are visible at a glance rather than requiring a manual scan of 100 rows.

**4. Pivot tables**
Built summary views by Equipment Type and by Hospital, aggregating average
utilization and total downtime cost, with a PivotChart to visualize the
breakdown.

## Key Findings

**PET-CT is significantly underutilized, and it's a systemic issue, not a
single-location problem.** Against a 65% target, PET-CT utilization ranged
from 27.00% to 44.00% across all 5 hospitals — every single location fell
short of target. The 17-point spread between the best (44.00%) and worst
(27.00%) performing hospital suggests that while underutilization affects
the equipment type broadly, its severity still varies meaningfully by
location, which is worth investigating further (e.g., patient volume,
staffing, or scheduling differences between sites).

**Lakeside Hospital has the highest downtime cost of any location, at
$13,185.** This stood out as the top downtime cost among all 5 hospitals in
the dataset, making it the clearest candidate for a closer look at
maintenance scheduling or equipment condition at that site.

## Limitations

- Data is simulated, not sourced from a real hospital or company, so exact
  figures shouldn't be treated as representative of actual operations.
- The 20-hour operating day used for utilization calculations is an
  assumption, not a confirmed real-world standard, and would need
  adjustment for different equipment types or hospital policies in a real
  analysis.
- Downtime cost is a simplified calculation (downtime hours × cost per
  hour) and doesn't account for indirect costs like patient rescheduling,
  staff idle time, or reputational impact.

## Tools
Microsoft Excel — Tables, XLOOKUP, Pivot Tables, PivotCharts, Conditional
Formatting

## Files in this repo
- `equipment_utilization_data.xlsx` — full dataset with formulas, pivot
  tables, and chart
- `images/` — screenshots of the pivot table and chart
- `README.md` — this file