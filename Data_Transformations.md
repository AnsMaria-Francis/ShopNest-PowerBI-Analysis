# Data Transformations and Data Model

This document describes the data preparation and modelling work carried out for the ShopNest Power BI report.

## 1. Source Data

The report uses nine source datasets:

- Customers
- Orders
- Order_items
- Order_payments
- Products
- Reviews
- Sellers
- Geolocations
- Product Category Translation

The Power BI model also contains a Date table and a Custom Calcs table.

## 2. Product Category Translation

The Product Category Translation dataset was merged with the Products table in Power Query. This made translated product category names available for the report visuals.

## 3. Date Table and Purchase Date

A dedicated Date table was created for the 2016–2018 reporting period. Its calculated columns include:

| Column | DAX |
|---|---|
| Month | `FORMAT('Date'[Date],"MMMM")` |
| Month Year | `FORMAT('Date'[Date], "MMM YYYY")` |
| Month_Number | `MONTH('Date'[Date])` |
| Quater | `"Q" & QUARTER('Date'[Date])` |
| Year | `YEAR('Date'[Date])` |
| Year_Month_Sort | `YEAR('Date'[Date]) * 100 + MONTH('Date'[Date])` |

The Orders table contains a `Purchase Date` calculated column:

```dax
Purchase Date = DATEVALUE(Orders[order_purchase_timestamp])
```

The Date table is related to Orders through `Date[Date]` (one side) and `Orders[Purchase Date]` (many side).

## 4. Data Model and Relationships

The Customers-to-Orders relationship was corrected to one-to-many, with Customers on the one side and Orders on the many side.

The model view shows these one-to-many relationships:

| One side | Many side |
|---|---|
| Customers | Orders |
| Orders | Reviews |
| Orders | Order_items |
| Orders | Order_payments |
| Products | Order_items |
| Sellers | Order_items |
| Date[Date] | Orders[Purchase Date] |

The model diagram is available in [Data_Model.png](Data_Model.png).

## 5. Measure Organisation

A dedicated table named `Custom Calcs` was created to organise DAX measures separately from the source data tables. It contains financial, order, delivery, product-rating and review-analysis measures.

See [DAX_Measures.md](DAX_Measures.md) for the complete measure formulas and business definitions.

## 6. Delivery Classification

The supplied `Delivery_status` calculated-column expression classifies records using the actual customer delivery date and estimated delivery date:

- A blank `order_delivered_customer_date` is classified as `Other Order Statuses`.
- An actual delivery date later than `order_estimated_delivery_date` is classified as `Delayed`.
- An actual delivery date on or before `order_estimated_delivery_date` is classified as `On-Time`.

The calculated column is:

```dax
Delivery_status =
IF(
    ISBLANK(Orders[order_delivered_customer_date]),
    "Other Order Statuses",
    IF(
        Orders[order_delivered_customer_date] >
        Orders[order_estimated_delivery_date],
        "Delayed",
        "On-Time"
    )
)
```

Eight records have an order status of `delivered` but a blank customer delivery date. These are included in `Other Order Statuses` under the stated classification logic. The supplied Delayed Orders and On-Time Orders measures reference `Order_items[Delivery_status]`, while the calculated-column expression above references the `Orders` table; the documentation preserves those references as supplied.

## 7. Supporting Documentation

- [DAX Measures](DAX_Measures.md)
- [Power BI Data Model](Data_Model.png)
