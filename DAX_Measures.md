# DAX Measures and Business Definitions

All measures below are organised in the **Custom Calcs** table in the Power BI model. The formulas preserve the table, column and measure names supplied for the project, including the spelling `Total Frieght`.

## 1. Financial Measures

### Average Order Value

```dax
Average Order Value = DIVIDE([Total Order Value],[Total Orders])
```

Divides Total Order Value by Total Orders.

### Total Frieght

```dax
Total Frieght = SUM(Order_items[freight_value])
```

Sums freight values from the Order_items table.

### Total Sales

```dax
Total Sales = SUM(Order_items[price])
```

Sums item prices from Order_items.

### Total Order Value

```dax
Total Order Value = [Total Frieght]+[Total Sales]
```

Adds freight to Total Sales.

### Total Revenue

```dax
Total Revenue =
SUM(Order_Payments[payment_value])
```

Sums payment values recorded in Order_Payments.

## 2. Order Measures

### Total Orders

```dax
Total Orders = DISTINCTCOUNT(Orders[order_id])
```

Counts distinct order IDs in Orders.

### Total Items Sold

```dax
Total Items Sold = COUNTROWS(Order_items)
```

Counts rows in Order_items.

## 3. Delivery Performance Measures

### Delayed Orders

```dax
Delayed Orders = CALCULATE(DISTINCTCOUNT(Order_items[order_id]),Order_items[Delivery_status] ="Delayed")
```

Counts distinct order IDs in Order_items with Delivery_status equal to `Delayed`.

### On-Time Orders

```dax
On-Time Orders = CALCULATE(DISTINCTCOUNT(Order_items[order_id]),Order_items[Delivery_status] ="On-Time")
```

Counts distinct order IDs in Order_items with Delivery_status equal to `On-Time`.

### Other Order Statuses

```dax
Other Order Statuses = CALCULATE(DISTINCTCOUNT(Orders[order_id]),Orders[Delivery_status] ="Other Order Statuses")
```

Counts distinct order IDs in Orders with Delivery_status equal to `Other Order Statuses`.

### Delivery Status Calculated Column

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

The classification assigns blank actual customer delivery dates to `Other Order Statuses`; dates later than the estimated delivery date to `Delayed`; and dates on or before the estimated date to `On-Time`.

**Column reference note:** The supplied calculated-column expression references `Orders[Delivery_status]`, while the Delayed Orders and On-Time Orders measures filter `Order_items[Delivery_status]`. Both references are retained exactly as supplied.

## 4. Product Rating and Review Measures

### Average Product Rating

```dax
Average Product Rating =
CALCULATE(
    AVERAGE(Reviews[review_score]),
    TREATAS(
        VALUES(Order_Items[order_id]),
        Reviews[order_id]
    )
)
```

Calculates the average review score after applying the order IDs from Order_Items to Reviews.

### Product Review Count

```dax
Product Review Count =
CALCULATE(
    COUNT(Reviews[review_id]),
    TREATAS(
        VALUES(Order_Items[order_id]),
        Reviews[order_id]
    )
)
```

Counts review IDs after applying the order IDs from Order_Items to Reviews.

### Top 10 Product Flag

```dax
Top 10 Product Flag =
VAR CurrentProduct =
    SELECTEDVALUE(Products[product_id])

VAR TopProducts =
    TOPN(
        10,
        ALL(Products[product_id]),
        [Average Product Rating], DESC,
        [Product Review Count], DESC,
        Products[product_id], ASC
    )

RETURN
    IF(
        NOT ISBLANK(CurrentProduct)
            && CONTAINS(
                TopProducts,
                Products[product_id], CurrentProduct
            ),
        1,
        0
    )
```

Returns 1 when the current product is included in the top 10 based on Average Product Rating (descending), Product Review Count (descending), and product ID (ascending) as the tie-breaker. Otherwise, it returns 0.

### Bottom 10 Product Flag

```dax
Bottom 10 Product Flag =
VAR CurrentProduct =
    SELECTEDVALUE(Products[product_id])

VAR BottomProducts =
    TOPN(
        10,
        ALL(Products[product_id]),
        [Average Product Rating], ASC,
        [Product Review Count], ASC,
        Products[product_id], ASC
    )

RETURN
    IF(
        NOT ISBLANK(CurrentProduct)
            && CONTAINS(
                BottomProducts,
                Products[product_id], CurrentProduct
            ),
        1,
        0
    )
```

Returns 1 when the current product is included in the bottom 10 based on Average Product Rating (ascending), Product Review Count (ascending), and product ID (ascending) as the tie-breaker. Otherwise, it returns 0.

## 5. Date Table and Purchase Date

The Date table covers the 2016–2018 reporting period. Its calculated columns are:

```dax
Month = FORMAT('Date'[Date],"MMMM")
```

```dax
Month Year = FORMAT('Date'[Date], "MMM YYYY")
```

```dax
Month_Number = MONTH('Date'[Date])
```

```dax
Quater = "Q" & QUARTER('Date'[Date])
```

```dax
Year = YEAR('Date'[Date])
```

```dax
Year_Month_Sort =
YEAR('Date'[Date]) * 100 + MONTH('Date'[Date])
```

`Year_Month_Sort` provides a numeric year-month sort key for chronological ordering. The column name `Quater` is preserved as supplied.

The Orders table uses this calculated column to derive the purchase date from the purchase timestamp:

```dax
Purchase Date = DATEVALUE(Orders[order_purchase_timestamp])
```

The relationship connects `Date[Date]` (one side) to `Orders[Purchase Date]` (many side).

## 6. Measure Inventory

The Custom Calcs table contains these measures:

- Average Order Value
- Average Product Rating
- Bottom 10 Product Flag
- Delayed Orders
- On-Time Orders
- Other Order Statuses
- Product Review Count
- Top 10 Product Flag
- Total Frieght
- Total Items Sold
- Total Order Value
- Total Orders
- Total Revenue
- Total Sales

## 7. KPI Formatting

The Executive Overview displays financial values with a currency symbol and Average Order Value to two decimal places. Order counts are displayed as whole numbers.
