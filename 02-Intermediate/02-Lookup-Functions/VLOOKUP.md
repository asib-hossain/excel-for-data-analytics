# VLOOKUP Function

## 1. What is it?
`VLOOKUP` searches for a value in the first column of a table and returns a value from another column in the same row.

## 2. Syntax
`=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])`

## 3. Example
Product codes are in A2:A5 and names in B2:B5. Find the name for the code in D2:
`=VLOOKUP(D2,A2:B5,2,FALSE)`

## 4. Expected result
Excel returns the matching product name. If no exact match exists, it returns #N/A.

## 5. Explanation
D2 is the lookup value, A2:B5 is the table, 2 selects its second column, and FALSE requests an exact match.

## 6. Data analytics use case
Retrieve product names, prices, or customer details from a reference table.

## 7. Common mistakes
- The lookup value must be in the first table column.
- Use FALSE for exact matching in ID/code lookups.
- The column index must be within the selected table.
- VLOOKUP returns values to the right of the lookup column.

## 8. Quick revision
Use `VLOOKUP(...,FALSE)` for an exact vertical lookup.
