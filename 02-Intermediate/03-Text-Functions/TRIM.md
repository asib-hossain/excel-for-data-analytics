# TRIM Function in Excel

## What is TRIM?

The `TRIM` function removes extra spaces from text.

It removes spaces at the beginning and end of text and reduces repeated spaces between words to a single space.

For example, we can use TRIM to clean names, product codes, and customer data.

## Syntax

```excel
=TRIM(text)
```

**Syntax Explanation**

- `text`: The text or cell reference that contains extra spaces.

**Example:**

```excel
=TRIM(A2)
```

Here:

- `A2` contains text with extra spaces.
- TRIM returns the cleaned text.

## Example Data

|   | A | B |
|---:|---|---|
| **1** | Customer Name | Clean Name |
| **2** |   Alice   Smith   | |
| **3** |   Rahim   Ahmed   | |
| **4** |   Sara Khan   | |

## Example 1: Remove Extra Spaces

**Formula** (enter in B2)

```excel
=TRIM(A2)
```

**Output**

```text
Alice Smith
```

**Explanation**

- `A2` contains extra spaces before, after, and between the words.
- TRIM removes the spaces at the beginning and end.
- It changes repeated spaces between words to one space.

## Example 2: Clean Another Name

**Formula** (enter in B3)

```excel
=TRIM(A3)
```

**Output**

```text
Rahim Ahmed
```

**Explanation**

The formula cleans the text in A3. You can copy the formula down to clean the other names.

## When to Use TRIM

We use TRIM to:

- Clean customer names.
- Remove extra spaces from product codes.
- Prepare imported data for analysis.
- Make text values consistent before using lookup or matching functions.

## Important Notes

- TRIM removes leading and trailing ordinary spaces.
- It reduces repeated ordinary spaces between words to one space.
- TRIM does not remove every kind of invisible character. For example, a nonbreaking space may need to be replaced separately.
- You can use a cell reference instead of typing text directly.
- Every Excel formula starts with `=`.

**Remember:** TRIM cleans extra ordinary spaces from text.
