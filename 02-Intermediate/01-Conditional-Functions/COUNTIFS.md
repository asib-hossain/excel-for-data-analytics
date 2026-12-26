# COUNTIFS Function in Excel

## What is COUNTIFS?

The `COUNTIFS` function counts rows or cells that match **two or more conditions**.

For example, we can count how many Paid orders belong to a selected region.

## Syntax

```excel
=COUNTIFS(criteria_range1, criteria1, [criteria_range2, criteria2], ...)
```

**Syntax Explanation**

- `criteria_range1`: The first range where Excel checks a condition.
- `criteria1`: The first condition.
- `criteria_range2`: Another range where Excel checks a condition.
- `criteria2`: The second condition.
- `...`: You can add more range-and-condition pairs.

Each condition range must be followed by its condition.

## Example Data

|   | A | B | C |
|---:|---|---|---:|
| **1** | Region | Payment Status | Sales |
| **2** | East | Paid | 100 |
| **3** | East | Open | 200 |
| **4** | West | Paid | 300 |
| **5** | East | Paid | 150 |

Assume the selected region is written in cell `E2`.

## Example: Count Paid Orders for the Selected Region

**Formula**

```excel
=COUNTIFS(A2:A5,E2,B2:B5,"Paid")
```

**Output when E2 contains East**

```text
2
```

**Formula Breakdown**

- `A2:A5`: The Region column.
- `E2`: The selected region.
- `B2:B5`: The Payment Status column.
- `"Paid"`: Count only rows with Paid status.

Excel counts a row only when the Region matches E2 **and** the Payment Status is Paid.

**Matching Rows**

|   | A | B | C |
|---:|---|---|---:|
| **2** | East | Paid | 100 |
| **5** | East | Paid | 150 |

There are two matching rows, so the result is `2`.

## COUNTIF vs COUNTIFS

| Function | What it does | Conditions |
|---|---|---:|
| COUNTIF | Counts cells that match one condition | One |
| COUNTIFS | Counts rows/cells that match multiple conditions | Two or more |

## When to Use COUNTIFS

We use COUNTIFS to:

- Count Paid orders for a selected region.
- Count customers from a city with a specific status.
- Count products in a category with low stock.
- Count records that meet multiple requirements.

## Important Notes

- COUNTIFS checks multiple conditions.
- All conditions must be true for a row to be counted (AND logic).
- Each criteria range must have a matching criteria.
- All criteria ranges should have the same size and shape.
- Use cell references, such as `E2`, when a condition may change.
- Put text criteria, such as `"Paid"`, inside double quotation marks.

**Remember:** COUNTIFS counts only the rows where every specified condition matches.
