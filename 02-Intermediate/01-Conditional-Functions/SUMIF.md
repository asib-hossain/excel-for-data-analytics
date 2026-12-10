# SUMIF Function in Excel

## What is SUMIF?

The `SUMIF` function adds numbers that match one condition.

For example, we can use SUMIF to find the total sales of one region or one product.

## Syntax

```excel
=SUMIF(range, criteria, [sum_range])
```

**Syntax Explanation**

- `range`: The cells where Excel checks the condition.
- `criteria`: The condition that Excel needs to check.
- `[sum_range]`: The cells that Excel will add. This part is optional.

**Example:**

```excel
=SUMIF(A2:A5,"East",C2:C5)
```

Here:

- `A2:A5` is the range where Excel checks the region.
- `"East"` is the condition.
- `C2:C5` is the range of sales values to add.

## Example Data

|   | A | B | C |
|---:|---|---|---:|
| **1** | Region | Product | Sales |
| **2** | East | Laptop | 25000 |
| **3** | West | Mouse | 500 |
| **4** | East | Keyboard | 1200 |
| **5** | North | Monitor | 15000 |

## Example 1: Find Total Sales for East Region

**Formula**

```excel
=SUMIF(A2:A5,"East",C2:C5)
```

**Output**

```text
26200
```

**Explanation**

- `A2:A5` checks the Region column.
- `"East"` selects rows where the region is East.
- `C2:C5` contains the sales values to add.

**Matching Rows**

|   | A | B | C |
|---:|---|---|---:|
| **1** | Region | Product | Sales |
| **2** | East | Laptop | 25000 |
| **4** | East | Keyboard | 1200 |

**Calculation**

```text
25000 + 1200 = 26200
```

## Example 2: Find Total Sales for a Product

**Formula**

```excel
=SUMIF(B2:B5,"Mouse",C2:C5)
```

**Output**

```text
500
```

**Explanation**

This formula checks the Product column and adds the sales value for Mouse.

## When to Use SUMIF

We use SUMIF to:

- Find sales for one region.
- Find sales for one product.
- Calculate expenses for one category.
- Add values that match one condition.

## Important Notes

- SUMIF checks one condition.
- The `sum_range` is optional.
- If `sum_range` is not given, Excel adds the values in `range`.
- Text conditions should be written inside double quotation marks.

**Remember:** SUMIF adds numbers that match one condition.
