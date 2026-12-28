# IFERROR Function in Excel

## What is IFERROR?

The `IFERROR` function returns a value you choose when a formula produces an error.

If the formula does not produce an error, Excel returns the normal result.

For example, we can use IFERROR to show a clear message instead of an error such as `#DIV/0!` or `#N/A`.

## Syntax

```excel
=IFERROR(value, value_if_error)
```

**Syntax Explanation**

- `value`: The formula or calculation that Excel checks.
- `value_if_error`: The result Excel returns if the formula produces an error.

**Example:**

```excel
=IFERROR(A2/B2,"Check value")
```

Here:

- `A2/B2` is the calculation.
- `"Check value"` is the message Excel shows if the calculation produces an error.

## Example Data

|   | A | B | C |
|---:|---:|---:|---|
| **1** | Total Sales | Orders | Average |
| **2** | 1000 | 5 | |
| **3** | 800 | 0 | |
| **4** | 600 | 3 | |

## Example 1: Calculate Average Without Showing an Error

**Formula** (enter in C2)

```excel
=IFERROR(A2/B2,"Check value")
```

**Output**

```text
200
```

**Explanation**

- Excel first calculates `A2/B2`.
- 1000 divided by 5 equals 200.
- Because there is no error, Excel returns 200.

## Example 2: Handle Division by Zero

**Formula** (enter in C3)

```excel
=IFERROR(A3/B3,"Check value")
```

**Output**

```text
Check value
```

**Explanation**

- B3 contains 0.
- Excel cannot divide 800 by 0, so the calculation produces an error.
- IFERROR returns `"Check value"` instead of showing the error.

## Example 3: Handle a Missing Lookup Result

Assume product codes are in A2:A4, product names are in B2:B4, and the requested code is in E2.

**Formula**

```excel
=IFERROR(XLOOKUP(E2,A2:A4,B2:B4),"Unknown code")
```

**Explanation**

If XLOOKUP cannot find the code, IFERROR returns `"Unknown code"`.

## When to Use IFERROR

We use IFERROR to:

- Handle division-by-zero errors.
- Show a clear message when a lookup fails.
- Keep reports easier to understand.
- Handle calculations that may produce errors.

## Important Notes

- IFERROR handles any Excel error, not only division-by-zero errors.
- If the formula is correct and has no error, IFERROR returns its normal result.
- The message in `value_if_error` must be inside double quotation marks when it is text.
- Do not hide errors if you need to investigate and fix the underlying problem.
- Every Excel formula starts with `=`.

**Remember:** IFERROR returns your chosen result when a formula produces an error.
