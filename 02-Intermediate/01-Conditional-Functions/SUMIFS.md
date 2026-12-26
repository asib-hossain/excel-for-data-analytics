# SUMIFS Function in Excel

## What is SUMIFS?

The `SUMIFS` function adds numbers that match **two or more conditions**.

For example, we can calculate Paid sales for a selected region. A row is included only when every condition is true.

## Syntax

```excel
=SUMIFS(sum_range, criteria_range1, criteria1, [criteria_range2, criteria2], ...)
```

**Syntax Explanation**

- `sum_range`: The cells that Excel will add.
- `criteria_range1`: The first range where Excel checks a condition.
- `criteria1`: The first condition.
- `criteria_range2`: The second range where Excel checks a condition.
- `criteria2`: The second condition.
- `...`: You can add more range-and-condition pairs.

**Important:** In `SUMIFS`, the `sum_range` comes first.

## Example Data

|   | A | B | C |
|---:|---|---|---:|
| **1** | Region | Payment Status | Sales |
| **2** | East | Paid | 100 |
| **3** | East | Open | 200 |
| **4** | West | Paid | 300 |
| **5** | East | Paid | 150 |

Assume the selected region is written in cell `E2`.

## Example: Find Paid Sales for the Selected Region

**Formula**

```excel
=SUMIFS(C2:C5,A2:A5,E2,B2:B5,"Paid")
```

**Output when E2 contains East**

```text
250
```

**Formula Breakdown**

- `C2:C5`: The Sales values to add.
- `A2:A5`: The Region column.
- `E2`: The selected region. Using a cell reference makes the formula reusable when E2 changes.
- `B2:B5`: The Payment Status column.
- `"Paid"`: Include only rows with Paid status.

**Matching Rows**

|   | A | B | C |
|---:|---|---|---:|
| **2** | East | Paid | 100 |
| **5** | East | Paid | 150 |

**Calculation**

```text
100 + 150 = 250
```

Excel adds a sale only when the Region matches E2 **and** the Payment Status is Paid.

## When to Use SUMIFS

We use SUMIFS to:

- Calculate Paid sales for a selected region.
- Calculate expenses for a category and month.
- Find sales for a product in a specific region.
- Add values that match multiple conditions.

## Important Notes

- SUMIFS checks multiple conditions.
- All conditions must be true for a row to be included (AND logic).
- The `sum_range` comes before the criteria ranges.
- All ranges should have the same number of rows and columns.
- Use cell references, such as `E2`, when the selected condition may change.
- Put text criteria, such as `"Paid"`, inside double quotation marks.

**Remember:** SUMIFS adds numbers only when all specified conditions match.
