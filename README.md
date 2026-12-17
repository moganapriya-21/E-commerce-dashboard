# E-commerce-dashboard
financial E - commerce Dashboard

#  Dashboard Design

## Objective
Design an interactive dashboard for business stakeholders.

## Dataset
Global E-Commerce Sales Dataset 2021 to 2024 (Kaggle, synthetic data, CC BY-SA 4.0)
10,000 orders, 26 columns

## Tool Used
Power BI Desktop (free)

## Files in this Repository
| File | Description |
|---|---|
| ecommerce_sales_dataset.csv | Dataset used |
| Sales_dashboard.pbix | Interactive Power BI dashboard |
| Dashboard_Summary.pptx | PPT summary |
| page1_overview.png | Overview page |
| page2_sales.png | Sales analysis page |
| page3_profit.png | Profit analysis page |
| interactive_demo.png | Dashboard filtered by year |

## Dashboard Pages
1. Overview: KPI cards, sales trend, category, region, top 5 customers, monthly performance
2. Sales Analysis: units sold, customers, average order value, segment, country map, top products
3. Profit Analysis: profit trend, margin, shipping days and cost, profit by region, shipping method

## Key KPIs
Total Sales, Total Profit, Profit Margin, Total Orders, Total Customers, Average Order Value, Units Sold, Average Shipping Days, Shipping Cost

## Interactivity
- Slicers: Year, Region, Customer Segment, Category
- Page navigation menu on the left
- Clear Filter button
- Time-series analysis with monthly trend charts

## Key Insights
1. Total sales are 5.28M and total profit is 1.44M (profit margin 27.21%).
2. Electronics is the top category with about 64% of sales.
3. Regular customers bring about 51% of sales.
4. October is the best month and February is the lowest.
5. Middle East earns the most profit by region.

## Design Choices
- One consistent color theme
- Right chart for the right data: line for trend, bar for comparison, donut for share
- Cards for totals on top, slicers on the left

## Screenshots
![Overview](<img width="1327" height="742" alt="page 1 _ Overview" src="https://github.com/user-attachments/assets/9f465657-d075-4838-b821-28767f1c9463" />)
![Sales Analysis](<img width="1322" height="740" alt="page 2_Sales" src="https://github.com/user-attachments/assets/e7abf574-2312-4ca3-b0bf-0001d0f2619e" />
)
![Profit Analysis](<img width="1328" height="732" alt="page 3_Profit" src="https://github.com/user-attachments/assets/ed45df56-1193-4370-8030-a85f8793ecfe" />
)
![Filtered by year](<img width="1313" height="740" alt="Interactive_demo" src="https://github.com/user-attachments/assets/79deb486-69fe-4886-8f4c-883da0a0266a" />)

## Interview Questions
1. **Key elements of a dashboard:** KPI cards, charts, filters, clear titles, consistent colors, simple layout.
2. **KPI:** Key Performance Indicator, a number that measures a business goal such as sales or profit.
3. **Slicers:** On-screen filters that filter all visuals when clicked.
4. **Power BI vs Tableau:** Power BI works well with Microsoft tools, uses DAX and is cheaper. Tableau is stronger in visual design.
5. **Making a dashboard interactive:** slicers, drill-through, tooltips, bookmarks, navigation buttons.
6. **Large datasets:** remove unused columns, aggregate data, use filters, incremental refresh.
7. **Trend analysis charts:** line chart, area chart, column chart.
