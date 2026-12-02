# Analyze Customer Order Fulfillment and Backorders

## Business Scenario

A distribution company is experiencing customer complaints about incomplete orders. 
Management wants to understand how frequently orders are being fulfilled partially and how much inventory is missing.

You receive a dataset containing:
- Order_ID
- Customer
- Product
- Quantity_Ordered
- Quantity_Shipped

## Business Question

Using Python and Pandas:
-  Calculate the quantity of each order that remains unfulfilled,
-  Identify orders with backordered quantities
-  Calculate the backorder rate (percentage of orders with incomplete fulfilment)
-  Grop the data by customer
-  Identify which customer has the highest total backordered quantity

## Sample Data

```python
import pandas as pd

data = {
    "Order_ID": [101, 102, 103, 104, 105, 106, 107],
    "Customer": ["A", "B", "A", "C", "B", "C", "A"],
    "Product": ["Energy", "Water", "Juice", "Energy",
                "Water", "Juice", "Energy"],
    "Quantity_Ordered": [100, 200, 150, 120, 100, 80, 200],
    "Quantity_Shipped": [100, 150, 100, 120, 100, 50, 150]
}

df = pd.DataFrame(data)
```

## Solution

```python
# Calculate backordered quantity
df["Backordered_Qty"] = (
    df["Quantity_Ordered"] - df["Quantity_Shipped"]
)

# Identify incomplete orders
df["Is_Backordered"] = df["Backordered_Qty"] > 0

# Calculate overall backorder rate
backorder_rate = (
    df["Is_Backordered"].sum() / len(df) * 100
)

# Group by customer
customer_performance = df.groupby("Customer").agg(
    Total_Orders=("Order_ID", "count"),
    Total_Ordered=("Quantity_Ordered", "sum"),
    Total_Shipped=("Quantity_Shipped", "sum"),
    Total_Backordered=("Backordered_Qty", "sum")
)

# Sort customers by backordered quantity
customer_performance = customer_performance.sort_values(
    "Total_Backordered",
    ascending=False
)

print(customer_performance)
print("Backorder Rate:", backorder_rate, "%")
```

## Interpretation

Expected output:
| Customer | Total Orders | Total Backordered |
| --- | --- | --- |
| A | 3 | 150 |
| B | 2 | 50 |
| C | 2 | 30 |

Overall backorder rate: 57.14%

4 out of 7 orders were not completely fulfilled.
