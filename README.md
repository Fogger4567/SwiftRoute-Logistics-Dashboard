# 🚚 SwiftRoute Logistics Dashboard | Power BI

An interactive 4-page Power BI dashboard analysing delivery performance for a logistics company across **6 hubs, 55 drivers and 45 vehicles**, helping operations managers spot bottlenecks, underperforming drivers and fleet reliability issues.

![Home Page](Screenshot/home.png)

---

## 📌 Business Problem
SwiftRoute Logistics needed a single view of its delivery operations to answer:
- Are we delivering on time, and is customer satisfaction holding up?
- Which hubs are over capacity or slowing deliveries down?
- Which drivers have the highest delay rates, and does experience affect performance?
- Which vehicles break down most often, and is fleet age a factor?

---

## 📊 Key Insights (April 2023 snapshot)

**Overall performance**
- **1,100 orders** delivered, down 5.9% from March (1,169).
- **On-time delivery rate of 80.1%**: roughly 1 in 5 orders arrived late.
- **CSAT fell to 84.6%** from 87.5% the previous month, the largest month-on-month decline among the KPIs.
- **Average delivery time improved slightly** to 35.5 hours (from 36.1).

**Hubs**
- On-time performance ranges from **86.0% at El Paso Hub to 75.4% at Houston Hub**, a gap of more than 10 percentage points.
- **Dallas Main Hub processed more orders than its capacity**, the only hub running over capacity.
- **San Antonio Hub was the fastest at 32 hours** and also ranked second for on-time delivery (85.6%).
- **Saturday is the slowest day** (39 hours on average) and **Thursday the fastest** (32 hours).

**Drivers**
- Delayed-delivery rates reach **46.2%** for the worst-performing driver; four drivers are at 40% or higher.
- **All drivers rated 1–2 stars have 2 years of experience or less**, pointing to an onboarding and training gap.

**Fleet**
- **12 of 45 vehicles (26.7%) were in maintenance**, leaving 33 active.
- **Breakdowns rise with vehicle age**: vehicles aged 7–8 years show the highest breakdown counts.
- **Freightliner M2 has the most breakdowns (153)**, followed by Mercedes Sprinter (92), which also carries the most orders.
- **Vans carry 62% of all orders** (684), followed by trucks (23%), pickups (10%) and box trucks (5%).

## 💡 Recommendations
1. **Rebalance volume** from Dallas Main Hub (over capacity) toward El Paso and San Antonio, which deliver faster and more reliably.
2. **Investigate Houston Hub**: it has the most capacity but the lowest on-time rate, so the issue is likely process, not space.
3. **Strengthen onboarding** for drivers in their first two years, and review routes for drivers with delay rates above 40%.
4. **Plan replacement or preventive maintenance** for older vehicles and the Freightliner M2 fleet, and add backup capacity for the Mercedes Sprinter vans that carry the most orders.
5. **Review Saturday staffing**, as weekend processing is the slowest of the week.

---

## 🗂️ Dashboard Pages
| Page | What it shows |
|---|---|
| **Home** | KPI cards with month-over-month comparison (Total Orders, On-Time Delivery Rate, CSAT %, Avg Delivery Time) plus hub, driver and fleet snapshots |
| **Drivers Overview** | Driver profile card (hiring date, experience, star rating, monthly deliveries), delay rate by driver, experience vs rating, and a monthly trend with a metric selector |
| **Hubs Overview** | Orders vs hub capacity, hub on-time ranking, and processing hours by hub and weekday |
| **Vehicles Overview** | Fleet status, breakdowns by model and vehicle, vehicle age vs breakdowns, orders by vehicle type |

### Screenshots
![Drivers](Screenshot/drivers.png)
![Hubs](Screenshot/Hubs.png)
![Vehicles](Screenshot/Vehicles.png)

---

## 🛠️ Skills & Features
- **Data modelling:** star schema with an Orders fact table, Drivers / Hubs / Vehicles dimension tables and a dedicated Date table
- **DAX:** KPI measures (On-Time Delivery Rate, Delayed Delivery Rate, CSAT %, Avg Delivery Time), previous-month comparisons, and dynamic text measures (e.g. "Barbara Garcia Made 17 Deliveries in March 2023")
- **Field parameters:** a slicer that switches the metric shown in the driver trend chart
- **Navigation:** sidebar page navigator and home buttons
- **Interactivity:** Year / Month slicers, driver selector, dynamic period titles
- **Design:** custom theme, icons, star-rating display and consistent page layout

## 🧰 Tools
Power BI Desktop · Power Query · DAX

## 📁 Repository Structure
```
├── SwiftRoute_Logistics_Dashboard.pbix
├── data/          # source datasets
├── screenshots/   # page images
└── README.md
```

## ▶️ How to Use
1. Download the `.pbix` file.
2. Open it in [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free).
3. If prompted, point the data source to the files in the `data` folder.

---

## 🙏 Credits
- Dataset: https://drive.google.com/drive/folders/14vsK25Z8bWO5Ag5e5d_NbGki4Cth-zaO
- Icons: Flaticon (flaticon.com)

## 👤 Author
**Satyanarayan Iyengar** · Supply Chain & Inventory Control Professional
[LinkedIn](www.linkedin.com/in/satyanarayan-iyengar) · [Email](foggert4567@gmail.com)
