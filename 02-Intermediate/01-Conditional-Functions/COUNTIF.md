# COUNTIF Function in Excel

## What is COUNTIF?

The `COUNTIF` function counts cells that match one condition.

For example, we can use COUNTIF to count how many orders belong to one region or how many orders have a Paid status.

## Syntax

```excel
=COUNTIF(range, criteria)
```

**Syntax Explanation**

- `range`: The cells where Excel checks the condition.
- `criteria`: The condition that Excel needs to check.

**Example:**

```excel
=COUNTIF(A2:A5,"East")
```

Here:

- `A2:A5` is the range where Excel checks the region.
- `"East"` is the condition.

## Example Data

|   | A | B | C |
|---:|---|---|---:|
| **1** | Region | Payment Status | Sales |
| **2** | East | Paid | 100 |
| **3** | East | Open | 200 |
| **4** | West | Paid | 300 |
| **5** | East | Paid | 150 |

## Example 1: Count Orders from East Region

**Formula**

```excel
=COUNTIF(A2:A5,"East")
```

**Output**

```text
3
```

**Explanation**

- `A2:A5` checks the Region column.
- `"East"` is the condition.
- Excel counts each cell where the region is East.

**Matching Cells**

| Cell | Region |
|---|---|
| A2 | East |
| A3 | East |
| A5 | East |

There are three matching cells, so the result is `3`.

## Example 2: Count Paid Orders

**Formula**

```excel
=COUNTIF(B2:B5,"Paid")
```

**Output**

```text
3
```

**Explanation**

This formula checks the Payment Status column and counts how many cells contain Paid.

## Example 3: Count Using a Cell Reference

Assume the region name is written in cell `E2`.

**Formula**

```excel
=COUNTIF(A2:A5,E2)
```

If `E2` contains East, the output is `3`. If you change E2 to West, the formula counts West instead.

## COUNTIF vs COUNTIFS

| Function | What it does | Conditions |
|---|---|---:|
| COUNTIF | Counts cells that match one condition | One |
| COUNTIFS | Counts cells/rows that match multiple conditions | Two or more |

## When to Use COUNTIF

We use COUNTIF to:

- Count orders from one region.
- Count products in one category.
- Count records with a specific status.
- Count cells that meet one condition.

## Important Notes

- COUNTIF checks one condition.
- COUNTIF counts matching cells; it does not add their values.
- Text conditions should be written inside double quotation marks.
- You can use a cell reference, such as `E2`, instead of typing the condition directly.
- COUNTIF can also use criteria such as `">100"` or `"<>Paid"`.

**Remember:** COUNTIF counts cells that match one condition.
