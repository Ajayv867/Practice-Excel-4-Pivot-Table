# 📈 Practice-Excel-4-Pivot-Table

This repository is my hands-on practice collection for **Pivot Tables & Power Pivot in Excel**. It is Part 4 of my Excel learning series, where I practice summarizing large datasets, building pivot charts and dashboards, and connecting multiple tables with the Data Model. I am learning Data Analytics (target role: MIS Executive / Junior Data Analyst), and Pivot Tables are one of the most-used tools in MIS and reporting work.

## 🖼️ Preview

![Excel Preview](excel-4-preview.png)

*The image above shows the `Sales_Data` sheet, the 1,000-order dataset used for most pivot table practice.*

## 📁 Files

| File | What it contains |
|---|---|
| [`Mastery Pivot Tables Power Pivot Solution1.xlsx`](https://github.com/Ajayv867/Practice-Excel-4-Pivot-Table/blob/59ba518924d86b9486a10d97f4d9b9fc311c25fa/Mastery%20Pivot%20Tables%20Power%20Pivot%20Solution1.xlsx) | Main file: lessons 4.1 to 4.13 with pivot tables, charts, slicers, timeline, Data Model and a hotel-booking assignment (34 sheets) |
| [`1 To 9 - Only Data 1.xlsx`](https://github.com/Ajayv867/Practice-Excel-4-Pivot-Table/blob/59ba518924d86b9486a10d97f4d9b9fc311c25fa/1%20To%209%20-%20Only%20Data%201.xlsx) | Pivot practice for lessons 1 to 9 on the sales dataset (16 pivot tables, 8 charts, 6 slicers) |
| [`1 To 9 - Only Data2.xlsx`](https://github.com/Ajayv867/Practice-Excel-4-Pivot-Table/blob/59ba518924d86b9486a10d97f4d9b9fc311c25fa/1%20To%209%20-%20Only%20Data2.xlsx) | Second practice set for lessons 1 to 9 (24 pivot tables, 4 charts, 2 slicers, drill-down sheets) |
| [`10 - Pivot table on Multiple sheets.xlsx`](https://github.com/Ajayv867/Practice-Excel-4-Pivot-Table/blob/59ba518924d86b9486a10d97f4d9b9fc311c25fa/10%20-%20Pivot%20table%20on%20Multiple%20sheets.xlsx) | One pivot table built on two sheets (Jan + Feb) using the Data Model |
| [`Power Pivot Mastery.xlsx`](https://github.com/Ajayv867/Practice-Excel-4-Pivot-Table/blob/59ba518924d86b9486a10d97f4d9b9fc311c25fa/Power%20Pivot%20Mastery.xlsx) | Three small tables (Sales_Data, Employee, Salary_Slabs) for practicing relationships in Power Pivot |

> 💡 Open the files in **Microsoft Excel (desktop)**. Pivot tables refresh automatically when the main file is opened, and the Data Model / Power Pivot features need Excel desktop.

## 🗂️ Datasets Used

**Sales dataset (1,000 orders, 2024):** `Order_ID`, `Order_Date`, `Product`, `Category`, `Region`, `City`, `State`, `Customer_Name`, `Order_Type`, `Customer_Age`, `Quantity`, `Price_Per_Unit`, `Total_Amount`, `Return`

- 7 products (Camera, Headphones, Laptop, Mobile, Smartwatch, TV, Tablet), 4 regions (West, North, South, East), 10 cities
- Checked: no blank cells, no duplicate Order_ID, and `Total_Amount = Quantity × Price_Per_Unit` for every row
- Total quantity: 5,512 | Total sales: ₹14,19,33,242

**Hotel booking dataset (661 bookings, December 2024):** `Booking Date`, `Check-in Date`, `Check-out Date`, `Room Type`, `Room Number`, `Customer Name`, `Number of Guests`, `Booking Source`, `Status`, `Payment Method`, `Total Cost`

## 📚 Main File: What's Inside

| Sheet | Topic | What I practiced |
|---|---|---|
| **4.1 - Introduction of Pivot Table** | Pivot Table Basics | Created my first pivot table to summarize sales data |
| **4.2 - Pivot Chart and Design** | Pivot Chart & Design | Built a pivot chart and changed the pivot table design and layout |
| **4.3 - Slicer in Pivot table** | Slicers | Added slicers to filter pivot tables and charts with one click |
| **4.4 - Time line in Pivot table** | Timeline | Filtered data by date using a Timeline |
| **4.5 - Top Bottom analysis** | Top / Bottom Analysis | Found top and bottom results; separate `West`, `South`, `North`, `East` sheets hold region-wise pivots |
| **4.6 - Pivot Table analyse Option** | Analyze Options | Used drill-down (double-click on a value); `Detail1` to `Detail4` hold the extracted details for each region |
| **4.7 - Calculated Field** | Calculated Field | Added a calculated field `Rewads_Points` using `IF(Quantity>=8,100,50)` inside the pivot table |
| **4.8 - Dynamic Range** | Dynamic Range | Used a named dynamic range (`Dynamic_Range`) as the pivot source so new rows are picked up |
| **4.9 - Autorefresh** | Auto Refresh | Practiced keeping the pivot table up to date when the source data changes |
| **4.10 - Multiple Pivot** | Multiple Pivots | Built several pivot tables from the same data; `Jan` and `Feb` hold monthly data |
| **4.11 - Show Values as in Pivot** | Show Values As | Practiced the Show Values As options to display values in different ways |
| **4.13 - Pivot Table Assignment** | Assignment | 10-question hotel booking assignment (see below) |

## 🏨 Assignment: Hotel Booking Analysis

I answered 10 questions on 661 bookings using pivot tables, each on its own sheet with a written answer. Key findings:

| # | Question | Result |
|---|---|---|
| 1 | Room occupancy by day | Lowest on 3 Dec (11 check-ins); 27 check-ins every day from 23 to 31 Dec |
| 2 | Total revenue by day | Highest on 26 Dec (₹6,32,308), lowest on 4 Dec (₹2,02,471) |
| 3 | Most booked room type | **Suite** (182 bookings, 27.5%) |
| 4 | Occupancy rate by room type | Suite 27.5%, Deluxe 25.9%, Double 24.7%, Single 21.9% |
| 5 | Most popular booking source | **Walk-in** (176 bookings) |
| 6 | Revenue by room type | **Suite** ₹38,39,393 (total ₹1,31,86,769) |
| 7 | Guest count by day | Highest on 29 Dec (73); total 1,643 guests |
| 8 | Most frequently booked rooms | **Room 118** (26 times); least booked: Room 104 (18 times) |
| 9 | Revenue by booking source | Walk-in ₹35,37,350 (26.8%), Website lowest (22.8%) |
| 10 | Top 5 revenue dates | 26, 30, 16, 24 and 21 Dec |

## 🛠️ Skills Covered

- Creating and designing Pivot Tables and Pivot Charts
- Filtering with Slicers and Timelines
- Top / Bottom analysis and drill-down
- Calculated Fields and Show Values As
- Dynamic ranges and auto refresh
- Pivot tables on multiple sheets with the Data Model
- Relationships between tables in Power Pivot

## 🎯 Learning Goals

- Summarize thousands of rows into clear reports within seconds
- Build interactive dashboards with slicers and charts
- Answer business questions from raw data
- Prepare for MIS Executive / Junior Data Analyst work

## 🚀 What's Next

More practice files will be added as I progress (Power Query, Dashboards, Power BI and more).

---

👤 **Author:** Ajay · [GitHub: Ajayv867](https://github.com/Ajayv867)
