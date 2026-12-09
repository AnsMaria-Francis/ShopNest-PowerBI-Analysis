# ShopNest – Power BI Sales & Operations Analysis

## Project Overview

ShopNest is an e-commerce sales and operations analysis project developed using Power BI. It brings together customer, order, product, payment, seller and review data to explore business performance across sales, product categories and order fulfilment.

The project demonstrates an end-to-end analytics workflow covering data preparation, data modelling, DAX calculations, interactive visualisation and drill-through reporting.

## Project Objectives

- Analyse sales and revenue trends across 2016–2018.
- Compare sales performance across product categories and customer states.
- Evaluate on-time and delayed order fulfilment.
- Explore payment method distribution.
- Analyse product ratings and customer reviews.
- Enable order-level investigation through drill-through navigation.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Data modelling, DAX and report development |
| Power Query | Data preparation and integration |
| DAX | Business measures and KPI calculations |
| CSV / Excel | Source data |

## Dataset

The project uses nine source datasets:

1. Customers
2. Orders
3. Order_items
4. Order_payments
5. Products
6. Reviews
7. Sellers
8. Geolocations
9. Product Category Translation

Two supporting tables were created in the Power BI model:

- **Date** – a dedicated date dimension for time-based analysis.
- **Custom Calcs** – a table used to organise DAX measures.

The reporting period covers 2016–2018.

## Dashboard Overview

The report contains two main analytical pages and one drill-through page.

### 1. Executive Overview

Presents a consolidated view of financial and operational performance.

**Key Performance Indicators**

| KPI | Reported value |
|---|---:|
| Total Order Value | $15,843,553.24 |
| Total Revenue | $16,008,872.12 |
| Total Orders | 99,441 |
| Average Order Value | $159.33 |
| On-Time Orders | 88,649 |
| Delayed Orders | 7,827 |
| Total Sales | $13,591,643.70 |
| Other Order Statuses | 2,965 |

**Visualisations and filters**
- Sales Performance by State
- Revenue Analysis by Year
- Top 10 Product Categories by Sales
- Year filter
- Customer State filter

![ShopNest Executive Overview](Dashboard/Executive_Overview.png)

### 2. Performance Analysis

Explores delivery performance, product ratings and payment methods.

**Visualisations**
- Delayed Orders by Category
- Monthly Delayed vs On-Time Orders
- Bottom 10 Product Rating
- Top 10 Product Rating
- Payment Method Analysis

![ShopNest Performance Analysis](Dashboard/Performance_Analysis.png)

### 3. Delivery Details – Drill-through Page

The Delivery Details page is configured as a Power BI drill-through page. It allows users to navigate from a relevant data point in the main report to order-level delivery information while retaining the selected data context.

The page displays:
- Order ID
- Purchase Date
- Actual Delivery Date
- Expected Delivery Date
- Delivery Status
- Total Orders
- On-Time Orders
- Delayed Orders

![ShopNest Delivery Details](Dashboard/Delivery_Details.png)

## KPI Definitions

| KPI | Business definition |
|---|---|
| Total Order Value | Total Sales plus Total Freight. |
| Total Revenue | Sum of payment values recorded in the Order_payments table. |
| Total Orders | Count of orders included in the report. |
| Average Order Value | Total Order Value divided by Total Orders. |
| On-Time Orders | Orders classified as delivered on or before the expected delivery date. |
| Delayed Orders | Orders classified as delivered after the expected delivery date. |
| Total Sales | Sum of item prices in the Order_items table, excluding freight. |
| Other Order Statuses | Orders outside the on-time and delayed delivery classifications. |

The Executive Overview reports 88,649 On-Time Orders, 7,827 Delayed Orders and 2,965 Other Order Statuses, which together account for 99,441 Total Orders.

**Data-quality consideration:** Eight records have an order status of `delivered` but no customer delivery date. These were treated as data-quality exceptions rather than highlighted as a separate business finding.

## Data Preparation and Modelling

The data preparation and modelling work included:

- Importing and working with the nine source datasets.
- Merging the Product Category Translation table with Products to use translated product category names.
- Creating a dedicated Date table for time-based reporting, with Date, Month, Month Year, Month Number and Quarter fields.
- Creating a `Purchase Date` calculated column from `Orders[order_purchase_timestamp]` using `DATEVALUE` and relating it to `Date[Date]`.
- Establishing relationships between the customer, order, review, product, order-item, payment and seller tables.
- Correcting the Customers-to-Orders relationship to one-to-many.
- Creating a Custom Calcs table to organise report measures.

### Data Model

The model view below shows the tables and their relationships in Power BI.

![ShopNest Power BI Data Model](Documentation/Data_Model.png)

For more detail, see [Data Transformations](Documentation/Data_Transformations.md).

## DAX Measures

DAX measures support the report's financial, order, delivery and product-rating analysis.

The key financial calculations include:

- **Total Sales** – sum of item prices.
- **Total Revenue** – sum of payment values.
- **Total Order Value** – Total Sales plus Total Freight.
- **Average Order Value** – Total Order Value divided by Total Orders.

The model also includes measures for Total Items Sold, On-Time Orders, Delayed Orders, Other Order Statuses, Average Product Rating, Product Review Count, Top 10 Product Flag and Bottom 10 Product Flag.

See [DAX Measures](Documentation/DAX_Measures.md) for formulas and metric definitions.

## Repository Structure

```text
ShopNest-PowerBI-Analysis/
├── README.md
├── Dashboard/
│   ├── Executive_Overview.png
│   ├── Performance_Analysis.png
│   └── Delivery_Details.png
└── Documentation/
    ├── Data_Model.png
    ├── DAX_Measures.md
    └── Data_Transformations.md
```

## How to View the Project

1. Browse the dashboard screenshots in the `Dashboard` folder.
2. Review the data model diagram in `Documentation`.
3. Read the DAX and data transformation documentation.
4. If the Power BI `.pbix` file is shared separately, open it using Power BI Desktop to interact with the report.

A live Power BI Service link is not included. The repository provides dashboard screenshots and supporting technical documentation.

## Project Contribution

The project involved preparing and integrating the source datasets, developing the Power BI data model, creating DAX measures, designing interactive report pages, analysing business performance and implementing drill-through navigation for order-level delivery analysis.
