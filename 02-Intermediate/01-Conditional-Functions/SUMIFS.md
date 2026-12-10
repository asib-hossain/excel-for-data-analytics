# SUMIFS Function in Excel

## What is SUMIFS?

The `SUMIFS` function adds numbers that match multiple conditions.

For example, we can find the total paid sales for one region.

## Syntax

```excel
=SUMIFS(sum_range, criteria_range1, criteria1, [criteria_range2, criteria2], ...)
```

**Syntax Explanation**

- `sum_range`: The cells that Excel will add.
- `criteria_range1`: The first range where Excel checks a condition.
- `criteria1`: The first condition.
- `[criteria_range2]`: Another range where Excel checks a condition. It is optional.
- `[criteria2]`: The second condition. It is optional.
- `...`: You can add more conditions.

**Example:**

```excel
=SUMIFS(C2:C5,A2:A5,"East",D2:D5,"Paid")
```

Here:

- `C2:C5` contains the sales values to add.
- `A2:A5` is the Region column.
- `"East"` is the first condition.
- `D2:D5` is the Payment Status column.
- `"Paid"` is the second condition.

## Example Data

|   | A | B | C | D |
|---:|---|---|---:|---|
| **1** | Region | Product | Sales | Status |
| **2** | East | Laptop | 25000 | Paid |
| **3** | East | Mouse | 500 | Unpaid |
| **4** | West | Keyboard | 1200 | Paid |
| **5** | East | Monitor | 15000 | Paid |

## Example 1: Find Paid Sales for East Region

**Formula**

```excel
=SUMIFS(C2:C5,A2:A5,"East",D2:D5,"Paid")
```

**Output**

```text
40000
```

**Explanation**

- `C2:C5` contains the sales values.
- `A2:A5` checks the Region column.
- `"East"` selects the East region.
- `D2:D5` checks the Status column.
- `"Paid"` selects paid sales.

Excel adds only the sales values where both conditions are true.

**Matching Rows**

|   | A | B | C | D |
|---:|---|---|---:|---|
| **1** | Region | Product | Sales | Status |
| **2** | East | Laptop | 25000 | Paid |
| **5** | East | Monitor | 15000 | Paid |

**Calculation**

```text
25000 + 15000 = 40000
```

## Example 2: Find Paid Sales for West Region

**Formula**

```excel
=SUMIFS(C2:C5,A2:A5,"West",D2:D5,"Paid")
```

**Output**

```text
1200
```

**Explanation**

This formula adds sales only when:

- Region is West.
- Status is Paid.

## When to Use SUMIFS

We use SUMIFS to:

- Find paid sales for one region.
- Calculate expenses for one category and month.
- Find sales for one product and region.
- Add numbers that match multiple conditions.

## Important Notes

- SUMIFS can check multiple conditions.
- All conditions must be true for a row to be included.
- `sum_range` comes first in SUMIFS.
- All ranges should have the same size.

**Remember:** SUMIFS adds numbers that match multiple conditions.
