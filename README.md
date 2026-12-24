<div align="center">

# -- ! Blinkit Sales, Customer & Delivery Analytics Dashboard ! --
### *A 3-Page Power BI Report on Quick-Commerce Revenue, Customer Behavior, and Delivery Operations*

[![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Measures-0C831F?style=for-the-badge&logo=microsoft&logoColor=white)](https://dax.guide/)
[![PowerQuery](https://img.shields.io/badge/Power%20Query-ETL-0078D4?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![Star Schema](https://img.shields.io/badge/Data%20Model-Star%20Schema-F8CB46?style=for-the-badge&logo=databricks&logoColor=black)](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)

<br/>

> *"In quick commerce, every minute counts — and every metric tells you where the minutes go."*

</div>

---

## 📋 Table of Contents

- [🖼️ Dashboard Preview](#️-dashboard-preview)
- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [🗃️ Part A — Data Model](#️-part-a--data-model)
- [📊 Part B — Dashboard Pages](#-part-b--dashboard-pages)
- [📁 Part C — Dataset Reference](#-part-c--dataset-reference)
- [🛠️ Tech Stack](#️-tech-stack)
- [⚙️ How to Run](#️-how-to-run)
- [📈 Results & Insights](#-results--insights)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 🖼️ Dashboard Preview

<div align="center">

**1. Sales Overview**

<img src="Outputs/1_Sales_overview.png" alt="Sales Overview Page" width="90%"/>

**2. Customer & Product**

<img src="Outputs/2_Customer_Product.png" alt="Customer and Product Page" width="90%"/>

**3. Delivery & Operations**

<img src="Outputs/3_Delivery_Operation.png" alt="Delivery and Operations Page" width="90%"/>

</div>

---

## 📌 Overview

The **Blinkit Analytics Dashboard** is an interactive Power BI report that analyzes a quick-commerce grocery business across **sales, customers, products, and deliveries**. It is built on a **star-schema data model** covering **91,431 orders** placed through **90 dark stores in 20 cities**.

The report has **three pages** with a shared sidebar and three global filters (Zone, Payment Mode, Membership Tier), covering:

- Revenue, order volume, and growth trends
- Category, city, and product performance
- New vs repeat customer behavior and order timing
- Delivery speed, on-time rate, cancellations, and returns
- Store-level and city-level operational performance

> **Data range:** 15 Dec 2024 to 14 Dec 2026

---

## 🎯 Problem Statement

> **Objective:** Give a quick-commerce business one place to see how much it sells, who buys, and how well it delivers.

| 📂 Business Question | 📄 Answered On | 🔍 Key Measures |
|---------------------|----------------|-----------------|
| How is revenue performing? | Sales Overview | Net Revenue, Orders, Avg Order Value, YoY Growth % |
| Who is buying and what sells best? | Customer & Product | Purchasing Customers, Units Sold, Repeat vs New Customers |
| How fast and reliable is delivery? | Delivery & Operations | Avg Delivery Time, On-Time %, Cancellation %, Return Rate % |

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 📑 **3 Report Pages** | Sales Overview, Customer & Product, Delivery & Operations |
| 🎛️ **3 Global Filters** | Zone · Payment Mode · Membership Tier, available on every page |
| 📐 **KPI Cards** | 5 headline metrics per page |
| 📈 **Year Comparison** | Monthly revenue compared across two years |
| 👥 **Customer Segmentation** | New vs repeat customers and customer mix |
| 🚴 **Delivery Tracking** | Monthly delivery time, on-time rate by city, and peak delivery hours |
| 🏬 **Store Scorecard** | Orders, average minutes, and on-time % per dark store |
| 🎨 **Branded Design** | Blinkit yellow-and-green theme with sidebar navigation |
| 🗃️ **Star Schema** | 8 dimension and 4 fact tables for flexible slicing |

---

## 🏗️ Project Structure

```
📦 blinkit-analytics-dashboard/
│
├── 📊 Blinkit_Analysis_Dashboard.pbix    ← Power BI report file
│
├── 📂 data/
│   ├── DimCustomer.csv                   ← Customer dimension (22,000)
│   ├── DimDate_1.csv                     ← Date dimension (730 days)
│   ├── DimTime.csv                       ← Time-of-day dimension (1,440 minutes)
│   ├── DimProduct_1.csv                  ← Product dimension (369 SKUs)
│   ├── DimStore.csv                      ← Dark store dimension (90 stores)
│   ├── DimDeliveryPartner.csv            ← Rider dimension (1,200 riders)
│   ├── DimPaymentMethod.csv              ← Payment methods (6)
│   ├── DimPromotion.csv                  ← Promotions (8)
│   ├── FactOrders.csv                    ← Order-level facts (91,431)
│   ├── FactOrderItems.csv                ← Item-level facts (342,784)
│   ├── FactDelivery.csv                  ← Delivery facts (88,915)
│   └── FactReturns.csv                   ← Return facts (2,379)
│
├── 🖼️ Outputs/
│   ├── 1_Sales_overview.png
│   ├── 2_Customer_Product.png
│   └── 3_Delivery_Operation.png
│
└── 📄 README.md                          ← Project documentation
```

---

## 🔄 Project Workflow

```
Raw CSV Files
      │
      ▼
┌──────────────────────────────────┐
│  Power Query: Import & Clean     │  ← Data types, naming, checks
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  Star-Schema Data Model          │  ← 8 dims + 4 facts, relationships
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  DAX Measures                    │  ← Revenue, AOV, YoY, On-Time %, Return %
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  3-Page Interactive Dashboard    │  ← KPIs, charts, filters, navigation
└────────────────┬─────────────────┘
                 │
                 ▼
   Sales, Customer & Delivery Insights ✅
```

---

## 🗃️ Part A — Data Model

### 🧩 1. Tables

| Table | Type | Rows | Grain |
|-------|------|------|-------|
| `FactOrders` | Fact | 91,431 | One row per order |
| `FactOrderItems` | Fact | 342,784 | One row per item in an order |
| `FactDelivery` | Fact | 88,915 | One row per delivered order |
| `FactReturns` | Fact | 2,379 | One row per returned item |
| `DimCustomer` | Dimension | 22,000 | One row per customer |
| `DimProduct` | Dimension | 369 | One row per SKU |
| `DimStore` | Dimension | 90 | One row per dark store |
| `DimDeliveryPartner` | Dimension | 1,200 | One row per rider |
| `DimPaymentMethod` | Dimension | 6 | One row per payment method |
| `DimPromotion` | Dimension | 8 | One row per promotion |
| `DimDate` | Dimension | 730 | One row per day |
| `DimTime` | Dimension | 1,440 | One row per minute of the day |

### 🔗 2. Relationships

```
                    DimDate    DimTime
                       │          │
DimCustomer ──┐        ▼          ▼
DimStore ─────┼────< FactOrders >─────── OrderID ───< FactOrderItems >── DimProduct
DimPayment ───┤            │                              │
DimPromotion ─┘            ├──────< FactDelivery >── DimDeliveryPartner
                           └──────< FactReturns
```

| From | To | Cardinality |
|------|----|-------------|
| `DimDate[DateKey]` | `FactOrders[DateKey]` | One-to-Many |
| `DimTime[TimeKey]` | `FactOrders[TimeKey]` | One-to-Many |
| `DimCustomer[CustomerID]` | `FactOrders[CustomerID]` | One-to-Many |
| `DimStore[StoreID]` | `FactOrders[StoreID]` | One-to-Many |
| `DimPaymentMethod[PaymentMethodID]` | `FactOrders[PaymentMethodID]` | One-to-Many |
| `DimPromotion[PromotionID]` | `FactOrders[PromotionID]` | One-to-Many |
| `DimProduct[ProductID]` | `FactOrderItems[ProductID]` | One-to-Many |
| `FactOrders[OrderID]` | `FactOrderItems[OrderID]` | One-to-Many |
| `FactOrders[OrderID]` | `FactDelivery[OrderID]` | One-to-One |
| `DimDeliveryPartner[DeliveryPartnerID]` | `FactDelivery[DeliveryPartnerID]` | One-to-Many |
| `FactOrderItems[OrderItemID]` | `FactReturns[OrderItemID]` | One-to-Many |

> Relationships are inferred from the shared key columns in the CSV files.

---

## 📊 Part B — Dashboard Pages

### 💰 Page 1 — Sales Overview

Tracks revenue, orders, and growth.

| KPI | Value |
|-----|-------|
| 💰 Net Revenue | ₹48.15M |
| 🛒 Orders | 91,431 |
| 💳 Avg Order Value | ₹541.50 |
| 👥 Customers | 18,659 |
| 📈 YoY Growth % | 1.19% |

**Visuals:** Monthly Revenue (2025 vs 2026 line chart) · Revenue by Category (donut) · Revenue by City (bar) · Top Product by Revenue (table)

| Category | Revenue Share |
|----------|---------------|
| Staples & Cooking | 27.79% |
| Fruits & Vegetables | 26.02% |
| Dairy & Bakery | 19.06% |
| Snacks & Beverages | 14.40% |
| Household Essentials | 12.73% |

| City | Revenue |
|------|---------|
| Mumbai | ₹5.6M |
| Delhi | ₹5.5M |
| Bengaluru | ₹5.5M |
| Hyderabad | ₹4.1M |
| Kolkata | ₹2.8M |

> **Insight:** Staples & Cooking and Fruits & Vegetables bring in over half of revenue. Mumbai, Delhi, and Bengaluru lead the cities, and the 2026 revenue line runs above 2025 for most of the year, peaking in October.

---

### 👥 Page 2 — Customer & Product

Shows who is buying and which products sell best.

| KPI | Value |
|-----|-------|
| 👥 Purchasing Customers | 18,659 |
| 🔁 Customer % | 83.50% |
| 💳 Avg Order Value | ₹541.50 |
| 📦 Units Sold | 4,33,389 |
| 🏷️ Active Products | 369 |

**Visuals:** Monthly Orders: New vs Repeat Customer (line) · Top Categories by Unit Sold (bar) · Top Product (table) · Customer Mix (donut) · Order by Time of Day (column)

| Time of Day | Orders |
|-------------|--------|
| 🌅 Morning | 22K |
| ☀️ Afternoon | 18K |
| 🌆 Evening | 45K |
| 🌙 Night | 7K |

| Top Product | Units Sold | Revenue |
|-------------|-----------|---------|
| Fresh Harvest Orange (2 kg) | 4,562 | ₹8,05,233.59 |
| Red Label Tea (500 g) | 2,559 | ₹6,73,399.98 |
| Farm Basket Apple (2 kg) | 1,653 | ₹6,23,342.72 |

> **Insight:** About **83.5%** of purchasing customers are repeat buyers, and repeat orders grow steadily through the year while new-customer orders slowly decline. **Evening** is the busiest time of day with 45K orders.

---

### 🚴 Page 3 — Delivery & Operations

Monitors speed, reliability, and store performance.

| KPI | Value |
|-----|-------|
| 📦 Delivered Orders | 88,915 |
| ⏱️ Avg Delivery | 12.52 min |
| ✅ On-Time Delivery % | 87.56% |
| ❌ Cancellation % | 2.75% |
| ↩️ Return Rate % | 2.65% |

**Visuals:** Average Delivery Time by Month · Delivery Status (donut) · On-time Delivery by City · Store Performance (table) · Peak Delivery Hours

| City | On-Time % |
|------|-----------|
| Ahmedabad | 94.87% |
| Chennai | 92.87% |
| Vadodara | 92.72% |
| Jaipur | 89.93% |
| Mumbai | 88.53% |

| Peak Hour | Orders |
|-----------|--------|
| 13:00 | 5,150 |
| 18:00 | 6,515 |
| 19:00 | 9,858 |
| 20:00 | 10,751 |
| 21:00 | 7,161 |

> **Insight:** Average delivery time holds steady between **12.4 and 12.6 minutes** all year, and **94.67%** of orders are delivered without a return. Demand peaks at **20:00** (10,751 orders). Store on-time rates vary widely, from about 75% to over 96%, which shows where operational fixes are needed.

---

### 🎛️ Global Filters

| Filter | Purpose |
|--------|---------|
| **Zone** | North · South · East · West · Central |
| **Payment Mode** | UPI · Credit Card · Debit Card · Cash on Delivery · Wallet · Net Banking |
| **Membership Tier** | Standard · Plus |

---

## 📁 Part C — Dataset Reference

| File | Columns |
|------|---------|
| `DimCustomer.csv` | `CustomerID`, `CustomerCode`, `HomeCity`, `SignupDate`, `Gender`, `AgeGroup`, `AcquisitionChannel`, `MembershipTier` |
| `DimDate_1.csv` | `DateKey`, `Date`, `Year`, `Quarter`, `MonthNumber`, `MonthName`, `YearMonth`, `YearMonthSort`, `ISOWeek`, `DayOfMonth`, `DayName`, `DayOfWeek`, `IsWeekend`, `FinancialYear` |
| `DimTime.csv` | `TimeKey`, `Time`, `Hour`, `Minute`, `HourLabel`, `DayPart`, `PeakPeriod` |
| `DimProduct_1.csv` | `ProductID`, `SKU`, `ProductName`, `Category`, `Subcategory`, `Brand`, `PackSize`, `ReferenceMRP`, `ReferenceUnitCost`, `StorageType` |
| `DimStore.csv` | `StoreID`, `StoreName`, `City`, `State`, `Zone`, `Country`, `StoreSize`, `AreaSqFt`, `OperatingModel` |
| `DimDeliveryPartner.csv` | `DeliveryPartnerID`, `RiderCode`, `City`, `VehicleType`, `EmploymentType` |
| `DimPaymentMethod.csv` | `PaymentMethodID`, `PaymentMethod`, `PaymentType` |
| `DimPromotion.csv` | `PromotionID`, `PromotionName`, `PromotionType`, `NominalDiscountPct` |
| `FactOrders.csv` | `OrderID`, `DateKey`, `TimeKey`, `CustomerID`, `StoreID`, `PaymentMethodID`, `PromotionID`, `OrderPlacedAt`, `OrderStatus`, `CancellationReason`, `PaymentStatus`, `ItemLineCount`, `OrderedUnits`, `MerchandiseGross`, `MerchandiseDiscount`, `MerchandiseAfterDiscount`, `RecognizedSalesBeforeRefund`, `RefundAmount`, `NetMerchandiseRevenue`, `DeliveryFee`, `HandlingFee`, `AmountPaidBeforeRefund`, `AmountPaidAfterRefund` |
| `FactOrderItems.csv` | `OrderItemID`, `OrderID`, `DateKey`, `TimeKey`, `CustomerID`, `StoreID`, `PaymentMethodID`, `PromotionID`, `ProductID`, `OrderStatus`, `Quantity`, `UnitMRP`, `UnitCost`, `GrossAmount`, `DiscountAmount`, `LineAmount`, `RecognizedSalesBeforeRefund`, `ReturnedQuantity`, `RefundAmount`, `NetMerchandiseRevenue`, `NetCOGS` |
| `FactDelivery.csv` | `DeliveryID`, `OrderID`, `DateKey`, `TimeKey`, `CustomerID`, `StoreID`, `PaymentMethodID`, `PromotionID`, `DeliveryPartnerID`, `OrderPlacedAt`, `AssignedAt`, `PickedUpAt`, `DeliveredAt`, `PromisedDeliveryMinutes`, `ActualDeliveryMinutes`, `TravelDistanceKm`, `OnTimeFlag`, `DeliveryStatus`, `FulfillmentRating`, `DeliveryCost` |
| `FactReturns.csv` | `ReturnID`, `OrderItemID`, `OrderID`, `DateKey`, `TimeKey`, `CustomerID`, `StoreID`, `PaymentMethodID`, `PromotionID`, `ProductID`, `ReturnDateKey`, `ReturnRequestedAt`, `ReturnReason`, `ReturnedQuantity`, `RefundAmount`, `RefundStatus` |

**Reference values**

| Field | Values |
|-------|--------|
| Product Categories | Fruits & Vegetables, Dairy & Bakery, Snacks & Beverages, Staples & Cooking, Household Essentials, Personal Care, Frozen & Ready to Eat, Baby Care, Pet Care, Others |
| Promotions | No Offer, Everyday Savings, Weekend Deal, Festive Special, New Customer Offer, Flash Sale, Member Offer, Free Delivery |
| Cities (20) | Ahmedabad, Bengaluru, Bhopal, Bhubaneswar, Chennai, Coimbatore, Delhi, Gurugram, Hyderabad, Indore, Jaipur, Kochi, Kolkata, Lucknow, Mumbai, Noida, Patna, Pune, Surat, Vadodara |

> ⚠️ **Data note:** This is a sample dataset created for analytics practice. Blinkit and its logo are trademarks of their owner, and the figures here are not real Blinkit data.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 📊 **Power BI Desktop** | Report building, visuals, and navigation |
| 🔄 **Power Query (M)** | Data import and cleaning |
| 📐 **DAX** | Measures for revenue, AOV, YoY growth, on-time %, and return rate |
| 🗃️ **Star Schema Modeling** | Dimension and fact table design |
| 📄 **CSV** | Source data format |

---

## ⚙️ How to Run

**Step 1 — Download the project**
```
Download or clone the repository, including the data folder and Blinkit_Analysis_Dashboard.pbix
```

**Step 2 — Open the report**
```
Open Blinkit_Analysis_Dashboard.pbix in Microsoft Power BI Desktop
```

**Step 3 — Point the data source to your folder**
```
Home → Transform Data → Data source settings → Change Source
Update the path to the folder where the CSV files are stored
```

**Step 4 — Refresh**
```
Click Refresh, then use the sidebar to switch pages and the filters to slice the data
```

---

## 📈 Results & Insights

- ✅ **Revenue** — ₹48.15M net revenue from 91,431 orders, with an average order value of ₹541.50
- 🛒 **Category mix** — Staples & Cooking (27.79%) and Fruits & Vegetables (26.02%) lead
- 🌍 **City leaders** — Mumbai, Delhi, and Bengaluru each bring in about ₹5.5M or more
- 🔁 **Loyal base** — 83.5% of purchasing customers are repeat buyers
- 🌆 **Evening demand** — 45K orders, far more than any other time of day
- ⏱️ **Fast delivery** — 12.52 minutes on average, with 87.56% delivered on time
- ❌ **Low losses** — 2.75% cancellations and 2.65% return rate
- 🏬 **Store gap** — On-time rates range from about 75% to over 96% across dark stores

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🗃️ **Scalable Model** | Star schema handles 340K+ order items smoothly |
| 🎛️ **Interactive** | Zone, payment, and membership filters apply across every page |
| 📊 **Complete View** | Sales, customers, products, and delivery in one report |
| 🏬 **Actionable** | Store and city tables point to where delivery needs work |
| 🎨 **Branded Design** | Clean yellow-and-green theme with simple sidebar navigation |
| 🔄 **Refreshable** | Replace the CSVs and refresh to update every page |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

> *This is an educational analytics project. Blinkit is a trademark of its respective owner and is used here for demonstration only. This project is not affiliated with or endorsed by Blinkit.*

---

## 👤 Author

<div align="center">

### Girish Gondaliya

[![GitHub](https://img.shields.io/badge/GitHub-girishgondaliya-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/girishgondaliya/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/girishgondaliya/)

> *"Data tells you what happened — good dashboards tell you what to do next."*

**🎓 Role:** Data Analyst | Power BI Developer \
**📍 Location:** India\
**🛠️ Skills:** Power BI · DAX · Power Query · Data Modeling · Data Visualization

</div>

---

## 🙏 Acknowledgements

- 📚 [Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/) — Official Power BI learning resources
- 🔢 [DAX Guide](https://dax.guide/) — DAX function reference
- 🔄 [Power Query Documentation](https://learn.microsoft.com/en-us/power-query/) — M language and data transformation
- 🌟 [Star Schema Guidance](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) — Data modeling best practices
- 💬 [Power BI Community](https://community.powerbi.com/) — Dashboard design help and inspiration

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: 24 December, 2026*

</div>
