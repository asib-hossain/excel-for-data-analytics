# SUM Function in Excel

## What is SUM?

The `SUM` function adds numbers in Excel.

It helps us find the total of numbers.

## Syntax

```excel
=SUM(number1, [number2], ...)
```

**Syntax Explanation**

- `SUM`: The function name. It tells Excel to add numbers.
- `number1`: The first number or cell reference.
- `[number2]`: Another number or cell reference. It is optional.
- `...`: You can add more numbers or cell references.

**Example:**

```excel
=SUM(B2:B5)
```

Here:

- `B2` means Column B, Row 2.
- `B5` means Column B, Row 5.
- `B2:B5` selects all cells from B2 to B5.

## Example Data

|   | A | B | C |
|---:|---|---:|---:|
| **1** | Product | Sales | Quantity |
| **2** | Laptop | 25000 | 2 |
| **3** | Mouse | 500 | 5 |
| **4** | Keyboard | 1200 | 3 |
| **5** | Monitor | 15000 | 1 |

## Example 1: Add a Range

**Formula**

```excel
=SUM(B2:B5)
```

**Output**

```text
41700
```

**Explanation**

- `SUM` adds the numbers.
- `B2:B5` selects cells from B2 to B5.
- Excel adds all the sales values in Column B.

**Calculation**

```text
25000 + 500 + 1200 + 15000 = 41700
```

## Example 2: Add Selected Cells

**Formula**

```excel
=SUM(B2,B3,B5)
```

**Output**

```text
40500
```

**Explanation**

This formula adds only B2, B3, and B5.

It does not add B4.

**Calculation**

```text
25000 + 500 + 15000 = 40500
```

## Example 3: Add Numbers Directly

**Formula**

```excel
=SUM(10,20,30,40)
```

**Output**

```text
100
```

**Explanation**

This formula adds numbers directly without using cell references.

**Calculation**

```text
10 + 20 + 30 + 40 = 100
```

## When to Use SUM

We use SUM to:

- Find total sales.
- Find total expenses.
- Add monthly income.
- Calculate total marks.
- Find the total of many numbers.

## Important Notes

- SUM ignores empty cells.
- SUM ignores text in cell references.
- We can add a range of cells or selected cells.
- Every Excel formula starts with `=`.

**Remember:** SUM is used to find the total of numbers.
