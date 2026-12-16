# UK Rail Journey Insights — Power BI Analytics Dashboard

An interactive 2-page Power BI report analyzing **31,653 UK rail ticket transactions** across **65 directional routes** from **January to April 2024**, uncovering revenue drivers, ticket purchasing behavior, payment preferences, and service reliability bottlenecks.

---

## Business Problem

Rail operators and commercial teams need clear visibility into how ticketing channels, fare classes, and operational disruptions affect revenue and punctuality. Raw ticketing logs contain inconsistent delay labels, unstandardized route pairs, and missing arrival timestamps for cancelled trips—making it difficult to answer core business questions:
- Which routes, ticket types, and travel classes generate the highest revenue?
- How does passenger demand fluctuate across days of the week?
- What is the true on-time performance rate across completed journeys, and which delay causes drive the most disruption?

---

## Dataset Overview

- **Source File:** `railway.csv`
- **Volume & Granularity:** 31,653 unique ticket transactions (`Transaction ID`) across 18 attributes
- **Timeframe:** January – April 2024 (analyzed by `Date of Journey`)
- **Key Fields:** Purchase date/time, purchase channel (`Online`/`Station`), payment method, railcard type, ticket class (`Standard`/`First Class`), ticket type (`Advance`/`Off-Peak`/`Anytime`), ticket price (`£`), departure/arrival stations, scheduled/actual arrival times, journey status (`On Time`/`Delayed`/`Cancelled`), and delay reason.

---

## Tools & Technologies

- **Power BI Desktop:** Interactive multi-page report design, KPI cards, slicers, and page navigation
- **Power Query (M):** Data type enforcement, text trimming/cleaning, and category standardization
- **DAX (Data Analysis Expressions):** Calculated columns (`Route`), dynamic `Calendar` date table, and explicit performance measures

---

## Methodology

1. **Data Cleaning & Standardization (Power Query):**
   - Enforced strict schema types across dates, timestamps, text categories, and currency (`Price`).
   - Preserved intentional nulls (`Reason for Delay` left blank for `On Time` journeys; `Actual Arrival Time` left unpopulated for the 1,880 `Cancelled` journeys).
   - Trimmed whitespace and standardized inconsistent delay descriptions (`Signal failure`, `Weather Conditions`, `Staff Shortage`).
2. **Data Modeling (DAX):**
   - Created a directional `Route` column (`Departure Station → Arrival Destination`) using `COMBINEVALUES` to distinguish outbound and return demand.
   - Built a dedicated `Calendar` table spanning the journey date range and connected it via a one-to-many single-direction relationship to `Railway[Date of Journey]`.
3. **KPI & Measure Engineering:**
   - Authored explicit DAX measures for `Total Ticket Purchased`, `Total Routes`, `Total Fare`, `Average Fare`, `On-Time Journeys`, `Completed Journeys` (`Journey Status <> "Cancelled"`), and `On-Time Rate` (`DIVIDE([On-Time Journeys], [Completed Journeys])`).
4. **Interactive Visualization & UX:**
   - Designed a 2-page layout (**Journey Overview** and **Route Performance**) with synchronized slicers (`Ticket Class`, `Purchase Type`, `Month`) and custom page navigation buttons.

---

## Dashboard Preview

### Page 1: Journey Overview
*Tracks overall ticket volume, revenue, average fare, weekday demand trends, ticket type share, top-earning routes, and delay causes.*

![Journey Overview Dashboard](<Overview Railway.png>)

### Page 2: Route Performance
*Evaluates service reliability (on-time vs. delayed vs. cancelled), revenue by ticket type and class, payment method breakdown, and route-level performance details.*

![Route Performance Dashboard](<Routes_Performance_railway.png>)

---

## Key Performance Indicators (KPIs)

| Metric | Value | Definition / Scope |
| :--- | :---: | :--- |
| **Total Tickets Purchased** | **31,653** | Distinct `Transaction ID` count |
| **Total Ticket Revenue** | **£741.92K** | Total ticket sales (`£741,921` exact) |
| **Average Fare Price** | **£23.40** | Mean ticket price across all bookings |
| **Total Active Routes** | **65** | Distinct directional station pairs |
| **Completed Journeys** | **29,773** | Total journeys excluding cancellations |
| **On-Time Journeys** | **27,481** | Journeys arriving on schedule |
| **Cancelled Journeys** | **1,880** | Journeys cancelled (`5.94%` of total tickets) |
| **On-Time Rate** | **92.3%** | Share of non-cancelled journeys arriving on time |

---

## Key Insights

- **Advance & Standard Tickets Anchor Revenue:** **Advance** tickets account for **55.48%** of all ticket purchases (ahead of **Off-Peak** at **27.65%** and **Anytime** at **16.87%**). Across every ticket tier, **Standard Class** substantially outsells First Class—led by **Advance Standard** at **£242,388** (vs. **£66,886** for Advance First Class).
- **Mid-Week Travel Peak:** Daily travel volume peaks on **Wednesday (4,692 journeys)**, followed by **Tuesday (4,607)** and **Thursday / Sunday (4,580 each)**, while **Friday (4,351)** records the lowest volume.
- **High Revenue Concentration on Intercity Corridors:** **London Kings Cross → York** is the #1 revenue-generating route at **£183K**, followed by **Liverpool Lime Street → London Euston (£113K)**, **London Paddington → Reading (£65K)**, **London Euston → Manchester Piccadilly (£61K)**, and **London St Pancras → Birmingham New Street (£53K)**.
- **Digital Payment Dominance:** **Credit Cards** generate **63.28%** of total revenue, followed by **Contactless (29.58%)** and **Debit Cards (7.14%)**.
- **Weather & Infrastructure Drive Delays:** Across **2,292 delayed journeys**, weather-related disruptions are the single largest driver (**927 journeys combined** across `Weather condition` [758] and `Weather Conditions` [169]), followed by **Technical Issues (472)**, **Signal Failures (451)**, **Staff Shortages (355)**, and **Traffic (87)**. *(Note: Consolidating the two `Weather` label variants in Power Query will unify that bar into a single 927-journey category.)*

---

## Business Recommendations

1. **Optimize Advance-Purchase Promotions & Off-Peak Upsells:** Since Advance Standard tickets drive the largest share of volume and revenue, introduce targeted dynamic pricing and First Class upgrade prompts during off-peak mid-week windows (Tuesday–Thursday) to increase average fare yield (`£23.40`).
2. **Prioritize Reliability Interventions on Top Corridors:** Focus proactive maintenance and contingency crew scheduling on high-revenue intercity routes—especially **London Kings Cross → York** and **Liverpool Lime Street → London Euston**—where signal failures and technical issues directly threaten high-value passenger satisfaction.
3. **Deploy Weather-Resilient Timetable Buffers:** Because weather accounts for over **40%** of all recorded delays (927 of 2,292), implement seasonal timetable buffers and automated passenger alerts during adverse weather forecasts to reduce cascading delays and cancellations.
4. **Streamline Checkout Around Credit & Contactless Flows:** With **92.86%** of revenue flowing through Credit Card and Contactless payments, prioritize one-tap contactless/mobile wallet checkout experiences to reduce booking friction.

---

## Skills Demonstrated

- **Data Wrangling & Quality Auditing:** Handling nulls appropriately, standardizing categorical text variants, and validating primary key uniqueness.
- **Dimensional Data Modeling:** Designing a star-schema-ready `Calendar` dimension and directional route keys.
- **DAX Business Logic:** Writing context-aware `CALCULATE` and `DIVIDE` measures for accurate operational KPIs.
- **Executive Storytelling & Dashboard UX:** Structuring KPI hierarchies, visual contrast, cross-filtering slicers, and intuitive multi-page navigation.

---

## Project Links & Author

- **Power BI Dashboard File:** [Agbele_Mayowa_Railway.pbix (Google Drive)](https://drive.google.com/file/d/1M4X7jxMQN4YiQv3tiYd4gFGICJP5jxCz/view?usp=sharing)
- **Case Study Article:** [From Ticketing Logs to Network Intelligence: Mastering the UK Rail Dataset in Power BI](https://medium.com)
- **Author:** Agbele Mayowa
