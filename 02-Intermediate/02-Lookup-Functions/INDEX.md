# INDEX Function

## 1. What is it?
`INDEX` returns a value from a range at a specified position.

## 2. Syntax
`=INDEX(array, row_num, [column_num])`

## 3. Example
Product names are in B2:B5. Return the second name:
`=INDEX(B2:B5,2)`

## 4. Expected result
Excel returns the value in B3, the second cell in the selected range.

## 5. Data analytics use case
Return a value from a selected position in a list or table.

## 6. Common mistakes
The row number is relative to the selected array, not necessarily the worksheet row number. Keep the position within the range.

## 7. Quick revision
`INDEX` returns the value at a position.
