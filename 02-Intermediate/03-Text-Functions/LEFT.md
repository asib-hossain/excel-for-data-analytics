# LEFT Function

## 1. What is it?
`LEFT` extracts a specified number of characters from the beginning of text.

## 2. Syntax
`=LEFT(text, [num_chars])`

## 3. Example
If A2 contains `DHK-1025`, extract the text before the hyphen:
`=LEFT(A2,FIND("-",A2)-1)`

## 4. Expected result
`DHK`

## 5. Explanation
FIND locates the hyphen. Subtracting 1 gives the number of characters before it. LEFT returns those characters.

## 6. Data analytics use case
Extract region codes, prefixes, or categories from structured IDs.

## 7. Common mistakes
- LEFT extracts from the start of text.
- Subtract 1 to exclude the separator.
- FIND returns an error if the separator is missing; use IFERROR if that case is expected.

## 8. Quick revision
`LEFT` extracts characters from the start of text.
