## Retail & Logistics Intelligence & Business Analytics
## Introduction
This project focuses on analysing retail sales and logistics operations by transforming raw business data into meaningful insights. Using Excel, MySQL, and Power BI, the project explores sales performance, customer behaviour, product profitability, returns, shipping costs, delivery performance, and warehouse and carrier operations.The objective is to understand how different parts of the business perform, identify areas that require improvement, and provide insights that support better commercial and operational decisions.The dataset contains fictional business records covering orders from 2022 to 2025. All monetary values are in USD.

## Problem Statement
Retail and logistics businesses must manage several connected activities, from generating sales and serving customers to processing orders and delivering products. Without proper analysis, it can be difficult to identify where revenue is generated, where costs are increasing, and which operational areas are underperforming.

## This project addresses key business questions, including:
* How are sales and profits performing over time?
* Which products, categories, customers, and stores contribute most to business performance?
* Are stores achieving their monthly sales and profit targets?
* What products are being returned most frequently, and why?
* How much does shipping cost, and how does it affect business performance?
* Which carriers provide better delivery performance?
* How frequently are deliveries delayed, and what are the common reasons?
* How do warehouses and shipping operations perform?

## Data Sourcing

The project uses selected datasets from the original Excel workbook. Each dataset contributes to a different part of the analysis:

| Dataset | Description | Key Fields |
| :--- | :--- | :--- |
| **Sales** | The main transaction dataset containing individual order lines. Provides the information needed to analyse revenue, costs, profit, sales channels, and order trends. | `OrderID`, `OrderDate`, `CustomerID`, `ProductID`, `Quantity`, `SalesAmount`, `TotalCost`, `Profit` |
| **Customers** | Customer profiles and relationship details supporting segmentation, purchasing behaviour, and customer activity analysis. | `CustomerID`, `Segment`, `LoyaltyTier`, `AcquisitionSource`, `SignupDate` |
| **Products** | Product catalog details including categories, brands, costs, and selling prices used to evaluate product performance and profitability. | `ProductName`, `Category`, `SubCategory`, `UnitCost`, `ListPrice` |
| **Returns** | Records returned products and their associated financial impact, essential for understanding return patterns and identifying products requiring attention. | `OrderLineID`, `ReturnDate`, `ReturnReason`, `ReturnedQuantity`, `RefundAmount`, `ItemCondition` |
| **Shipments** | Order dispatch details, expected versus actual delivery dates, shipping costs, and delivery status supporting shipping cost and delivery performance analysis. | `OrderID`, `WarehouseID`, `CarrierID`, `ShipMode`, `ShipDate`, `PromisedDate`, `DeliveryDate`, `ShippingCost` |
| **Stores** | Business store locations, regions, and associated warehouses allowing performance comparisons across locations. | Store locations, regions, associated warehouses |
| **Warehouses** | Warehouse location and capacity information connecting shipment activity to the facilities handling deliveries. | Warehouse location, capacity |
| **Carriers** | Delivery provider details supporting comparisons between carriers and shipping costs. | Carrier names, service levels, rates per kilogram |
| **SalesTargets** | Monthly sales and profit targets for each store used to compare actual performance against business expectations. | Monthly sales targets, monthly profit targets, store identifiers |
| **Calendar** | Dedicated date table containing calendar and fiscal attributes supporting consistent time-based analysis across dashboards. | Year, quarter, month, week, weekday, fiscal periods |

## Data Transformation & Cleaning
Before analysis, the datasets are inspected and prepared to improve data consistency and reliability.

## The preparation process includes:
* Reviewing table structures, column names, and data types.
* Checking for duplicate records and missing values.
* Standardising date formats and inconsistent text values.
* Identifying invalid or unusual numerical values.
* Checking identifiers to ensure records can be connected correctly.
* Validating sales amounts, costs, discounts, profits, and other important calculations.
* Reviewing shipment dates, delivery statuses, and return records for consistency.
Original source data is preserved, while working copies are used where changes are required. This helps maintain data integrity and makes the preparation process easier to review.

![Dashboard](Excel.png)

## Data Modeling & Table Relationships

To support cross-functional analysis across retail sales, fulfillment logistics, product returns, and store targets, the dataset was structured into a multi-fact **galaxy (constellation) schema** in Power BI connecting **10 tables** (fact tables, dimension tables, and a central calendar table):

### **Core Fact & Transaction Tables**

* **Sales:** The central transaction fact table recording individual order lines (`OrderLineID`), revenue, discounts, payment methods, and sales channels.
* **Shipments:** Tracks order fulfillment and delivery execution (`CarrierID`, `ShipDate`, `DeliveryDate`, `DeliveryStatus`, and delay metrics).
* **Returns:** Captures post-purchase product returns, refund amounts, item conditions, and return reasons.
* **SalesTargets:** Stores monthly store-level sales and profit benchmarks (`StoreID`, `Month`, `SalesTarget`, `ProfitTarget`) for actual-versus-target variance analysis.

### **Dimension & Lookup Tables**

* **Calender (Date Dimension):** Connects via active **One-to-Many (`1:*`)** relationships to `Sales` (`OrderDate`), `SalesTargets` (`Month`), and `Customers`, with inactive date relationships to `Shipments` and `Returns` so time-intelligence calculations can switch between order dates, shipping dates, and return dates dynamically.
* **Products:** Connects via active **One-to-Many (`1:*`)** relationships to both `Sales` and `Returns` (`ProductID`), enabling unified category, brand, pricing, and margin reporting.
* **Customers:** Connects via active **One-to-Many (`1:*`)** relationships to `Sales` and `Returns` (`CustomerID`) to analyze loyalty tiers, acquisition sources, and repeat purchasing behavior.
* **Stores:** Connects via active **One-to-Many (`1:*`)** relationships to `Sales`, `SalesTargets`, and `Customers` (`StoreID`), enabling regional and branch-level performance comparisons.
* **Warehouses & Carriers:** Connect via **One-to-Many (`1:*`)** relationships to `Shipments` (`WarehouseID` and `CarrierID`) to evaluate fulfillment capacity, carrier reliability, and shipping costs.

  ![Dashboard](Rela.png)

### **Handling Ambiguity & Multi-Date Filtering**

* **Single-Direction Filtering (`1:*`):** Dimension tables filter down into fact tables cleanly to prevent circular filter propagation across shared dimensions.
* **Inactive Relationships (Dotted Lines):** Secondary paths—such as `Returns` to `Sales` (`OrderLineID`), `Shipments` to `Sales` (`OrderID`), and secondary date links on `Calender`—are intentionally kept inactive to avoid ambiguous filter paths, and are activated inside specific DAX measures using `USERELATIONSHIP()` when needed.

## Power BI Dashboards & Analysis

The Power BI report consists of four dashboards, each designed to answer a specific group of business questions.

## 1. Executive Overview

Provides a high-level summary of the business's overall performance. It brings together key indicators such as total revenue, gross profit, profit margin, order volume, average order value, and sales target achievement.The dashboard helps management quickly understand business performance, identify important trends, and see which areas require further investigation.

![Dashboard](Exec.png)

## 2. Returns Analysis

Focuses on understanding product returns and their impact on the business. It examines return quantities, refund amounts, return rates, product return patterns, and common reasons for returns.The objective is to identify products and patterns contributing most to returns and provide insights that can help reduce avoidable losses.

![Dashboard](Retu.png)

## 3. Customers Analysis

Explores customer purchasing behaviour, customer segments, loyalty levels, and contribution to business performance. It examines customer activity, purchasing frequency, repeat customers, and customer value.This dashboard helps the business understand its customer base, identify valuable customers, and recognise opportunities to improve customer retention.

![Dashboard](Cus.png)

## 4. Shipping Analysis

Evaluates the cost and efficiency of delivery operations. It focuses on shipping expenses, delivery times, late shipments, delivery status, shipping methods, and carrier performance.The dashboard helps identify expensive shipping operations, delivery delays, and differences in carrier performance, supporting better logistics and cost-management decisions.

![Dashboard](Shipp.png)

## Business Recommendations
The analysis can support practical decisions across several areas:
* Sales performance: Focus on products, categories, and stores that contribute strongly to revenue and profit. Investigate locations that consistently fall below their targets.
* Product management: Review products with weak sales, low profitability, or high return volumes to identify opportunities for improvement.
* Customer retention: Use customer purchasing patterns and loyalty information to identify valuable customers and improve retention strategies.
* Returns management: Investigate common return reasons and products with high return activity to reduce avoidable refunds.
* Shipping cost control: Compare shipping expenses across carriers, service levels, and shipment weights to identify opportunities for cost optimisation.
* Delivery performance: Monitor late deliveries and delay reasons to identify operational weaknesses and improve delivery reliability.
* Warehouse operations: Use shipment activity and warehouse capacity information to support better distribution and operational planning.
  
The final recommendations should be prioritised according to the actual findings revealed by the SQL analysis and Power BI dashboards.

## Conclusion
This project demonstrates how data analytics can connect retail performance with logistics operations to provide a broader understanding of business performance.Through data preparation, SQL analysis, data modelling, DAX calculations, and Power BI visualisation, the project transforms multiple business datasets into an interactive reporting solution.The final outcome is a structured analytical view that helps identify performance gaps, monitor important business indicators, and support more informed commercial and operational decisions.
