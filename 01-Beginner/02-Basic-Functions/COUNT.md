# COUNT Function

## 1. What is it?
`COUNT` counts cells that contain numbers.

## 2. Syntax
`=COUNT(value1, [value2], ...)`

## 3. Example
If B2:B5 contains 120, 150, a blank cell, and 130, `=COUNT(B2:B5)` returns **3**.

## 4. Explanation
COUNT counts numeric values. It does not count text or empty cells.

## 5. Data analytics use case
Count records containing numeric sales values or measurements.

## 6. Common mistakes
Do not use COUNT to count text. Use COUNTA for non-empty cells or COUNTIF/COUNTIFS for criteria-based counts.

## 7. Quick revision
Use `COUNT` to count numeric cells.
