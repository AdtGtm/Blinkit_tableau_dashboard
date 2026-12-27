# Blinkit Sales Dashboard (Tableau)

I built this interactive Tableau dashboard to look at Blinkit's sales, orders, ratings, and how different outlets and product types are doing.

![Blinkit Dashboard](blinkit_dashboard_image.png)

## Quick Numbers
- **Total Sales:** ₹1,201.7K
- **Average Sales:** ₹141.0
- **Total Orders:** 8,523
- **Average Rating:** 4.0

## What's Inside
- **Metric Dropdown:** Switch the charts between Total Sales, Average Sales, Total Orders, and Average Rating.
- **Filters:** Filter everything by Item Type, Outlet Size, Outlet Location, and Outlet Type.
- **Charts:** KPI cards at the top, a trend line by outlet establishment year, bar charts for item types and fat content, donut charts for fat content and outlet size, a funnel-style chart for outlet locations, and a small summary table for outlet types.
- **Tooltips:** Hover over any chart to see extra/hidden details that aren't shown on the screen, for example, the percentages of the content in a portion or total item weight in the _Item Type_ bar chart.

## Data Cleaning in MS-Excel
I included both the raw and cleaned Excel files here. Before building the dashboard, I cleaned (standardized) up the `Item Fat Content` column so the labels matched properly (turning short forms like `LF`, `low fat`, and `reg` into `Low Fat` and `Regular`) and filled nearly 1400 blank item weights with appropriate values leaving only 4 blank. 
I also left `Item Weight` out of the charts because it did not seem to drive sales per item and it did not add much decision-making value to a sales dashboard. Leaving it out helped the layout stay clean and easy to read.

## Key Findings
- Fruits & Vegetables exhibits the highest sales among item categories; meanwhile, seafood was among the lowest in sales.
- Supermarket Type 1 generated the highest total sales among outlet types.
- Tier 3 outlets recorded the highest sales among location tiers.
- The medium-sized outlet produced considerably more sales than the other outlet sizes. 
- Low-fat food generated more sales than regular food.
  

## Files Here
- `Blinkit_dashboard.twbx` – The Tableau file with the data saved inside
- `Blinkit_raw_data.xlsx` – The original dataset
- `Cleaned_Blinkit_data.xlsx` – The cleaned dataset used in the dashboard
- `blinkit_dashboard_image.png` – Screenshot of the dashboard

Made by Aditi Gautam
