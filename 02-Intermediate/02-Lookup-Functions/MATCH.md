# MATCH Function

## 1. What is it?
`MATCH` returns the relative position of a value within a range.

## 2. Syntax
`=MATCH(lookup_value, lookup_array, [match_type])`

## 3. Example
Product codes are in A2:A5. Find the exact position of the code in D2:
`=MATCH(D2,A2:A5,0)`

## 4. Expected result
If the matching code is in A4, the result is **3**, because A4 is the third cell in A2:A5.

## 5. Explanation
The third argument 0 requests an exact match. MATCH returns a position, not the matched cell's value.

## 6. Data analytics use case
Find the position of a product, customer, or category before using INDEX.

## 7. Common mistakes
- Use 0 for exact matching.
- The result is relative to the selected range.
- Check that the lookup value matches the data type and value.

## 8. Quick revision
`MATCH` finds the position of a value.
