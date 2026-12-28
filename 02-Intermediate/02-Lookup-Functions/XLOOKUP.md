# XLOOKUP Function in Excel

## What is XLOOKUP?

The `XLOOKUP` function searches for a value in one range and returns a related value from another range.

For example, we can use XLOOKUP to find a product name or price from a product code.

## Syntax

```excel
=XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found], [match_mode], [search_mode])
```

**Syntax Explanation**

- `lookup_value`: The value that Excel needs to find.
- `lookup_array`: The range where Excel searches for the value.
- `return_array`: The range that contains the result to return.
- `[if_not_found]`: The result to return if no match is found. This part is optional.
- `[match_mode]`: Controls how Excel matches the value. The default is exact match.
- `[search_mode]`: Controls the search direction. The default is first to last.

**Example:**

```excel
=XLOOKUP(E2,A2:A5,B2:B5,"Unknown code")
```

Here:

- `E2` contains the product code to find.
- `A2:A5` is the range where Excel searches.
- `B2:B5` contains the product names to return.
- `"Unknown code"` appears if the code is not found.

## Example Data

|   | A | B | C |
|---:|---|---|---:|
| **1** | Product Code | Product | Price |
| **2** | P101 | Laptop | 55000 |
| **3** | P102 | Mouse | 800 |
| **4** | P103 | Keyboard | 1500 |
| **5** | P104 | Monitor | 18000 |

Assume the requested product code is entered in cell E2.

|   | E |
|---:|---|
| **1** | Requested Code |
| **2** | P102 |

## Example 1: Find a Product Name

**Formula**

```excel
=XLOOKUP(E2,A2:A5,B2:B5,"Unknown code")
```

**Output**

```text
Mouse
```

**Explanation**

- `E2` contains P102.
- Excel searches for P102 in A2:A5.
- It finds P102 in A3.
- Excel returns the product name from B3, which is Mouse.

## Example 2: Find a Product Price

**Formula**

```excel
=XLOOKUP(E2,A2:A5,C2:C5,"Unknown code")
```

**Output**

```text
800
```

**Explanation**

The lookup range is still A2:A5, but the return range is C2:C5. Excel returns the price for the matching product code.

## Example 3: Handle a Code That Does Not Exist

If E2 contains P999, use the same formula:

```excel
=XLOOKUP(E2,A2:A5,B2:B5,"Unknown code")
```

**Output**

```text
Unknown code
```

Excel returns the message because P999 is not in the lookup range.

## XLOOKUP vs VLOOKUP

| Function | What it does |
|---|---|
| XLOOKUP | Searches one range and returns a related value from another range |
| VLOOKUP | Searches the first column of a table and returns a value from a column to its right |

## When to Use XLOOKUP

We use XLOOKUP to:

- Find product names using product codes.
- Find prices from a product table.
- Retrieve customer information.
- Match IDs between datasets.
- Return a message when a value is not found.

## Important Notes

- XLOOKUP uses exact match by default.
- The lookup range and return range should have compatible sizes.
- XLOOKUP can return values from a column on either side of the lookup range.
- The `if_not_found` argument is optional, but it is useful for showing a clear message.
- XLOOKUP is available in Microsoft 365 and newer supported Excel versions. It is not available in some older Excel versions.
- Every Excel formula starts with `=`.

**Remember:** XLOOKUP finds a value in one range and returns related information from another range.
