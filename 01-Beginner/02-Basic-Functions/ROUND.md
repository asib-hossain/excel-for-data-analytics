# ROUND Function in Excel

## What is ROUND?

The `ROUND` function rounds a number to a specified number of digits.

For example, we can use ROUND to show prices with two decimal places or round sales figures to a whole number.

## Syntax

```excel
=ROUND(number, num_digits)
```

**Syntax Explanation**

- `number`: The number or cell reference that you want to round.
- `num_digits`: The number of digits to which Excel will round the number.
  - Positive number: Rounds to decimal places.
  - `0`: Rounds to the nearest whole number.
  - Negative number: Rounds to the left of the decimal point.

**Example:**

```excel
=ROUND(B2,2)
```

Here:

- `B2` contains the number.
- `2` tells Excel to keep two decimal places.

## Example Data

|   | A | B |
|---:|---|---:|
| **1** | Product | Price |
| **2** | Laptop | 1250.678 |
| **3** | Mouse | 45.6 |
| **4** | Monitor | 1487.25 |

## Example 1: Round a Price to Two Decimal Places

**Formula**

```excel
=ROUND(B2,2)
```

**Output**

```text
1250.68
```

**Explanation**

- `B2` contains 1250.678.
- `2` tells Excel to keep two digits after the decimal point.
- Excel rounds the third decimal digit and returns 1250.68.

## Example 2: Round to a Whole Number

**Formula**

```excel
=ROUND(B3,0)
```

**Output**

```text
46
```

**Explanation**

The `0` tells Excel to round the number to the nearest whole number.

## Example 3: Round to the Nearest Ten

**Formula**

```excel
=ROUND(B4,-1)
```

**Output**

```text
1490
```

**Explanation**

The `-1` tells Excel to round to the nearest ten.

## When to Use ROUND

We use ROUND to:

- Show prices with two decimal places.
- Round sales and revenue figures.
- Prepare clean financial reports.
- Make calculated results easier to read.

## Important Notes

- ROUND changes the calculated value; number formatting only changes how a value is displayed.
- Use a positive `num_digits` for decimal places.
- Use `0` to round to a whole number.
- Use a negative `num_digits` to round to tens, hundreds, and so on.
- Every Excel formula starts with `=`.

**Remember:** ROUND changes a number to the nearest value at the number of digits you choose.
