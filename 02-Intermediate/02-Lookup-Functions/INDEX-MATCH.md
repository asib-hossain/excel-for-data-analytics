# INDEX + MATCH

## 1. What is it?
INDEX + MATCH combines two functions. MATCH finds a position, and INDEX returns the value at that position.

## 2. General formula
`=INDEX(return_range,MATCH(lookup_value,lookup_range,0))`

## 3. Example
Product codes are in A2:A5, names in B2:B5, and the code to search is in D2:
`=INDEX(B2:B5,MATCH(D2,A2:A5,0))`

To show a friendly message if no match is found:
`=IFERROR(INDEX(B2:B5,MATCH(D2,A2:A5,0)),"Unknown code")`

## 4. Expected result
Returns the matching product name, or **Unknown code** if the code is not found.

## 5. Explanation
MATCH searches A2:A5 for D2 and returns a relative position. INDEX uses that position to return the corresponding name from B2:B5. IFERROR handles a lookup error.

## 6. Data analytics use case
Match product codes to names, customer IDs to details, or IDs to categories.

## 7. Common mistakes
- Lookup and return ranges should have the same number of rows.
- Use 0 in MATCH for exact matching.
- Ensure lookup values use compatible data types.

## 8. Quick revision
MATCH finds the position; INDEX returns the value.
