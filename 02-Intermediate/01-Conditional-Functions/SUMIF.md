# SUMIF Function

## 1. What is it?
`SUMIF` adds values that meet one condition.

## 2. Syntax
`=SUMIF(range, criteria, [sum_range])`

## 3. Example
Regions are in A2:A6 and sales are in B2:B6. Calculate sales for East:
`=SUMIF(A2:A6,"East",B2:B6)`

## 4. Expected result
The total of sales for rows where the region is East.

## 5. Data analytics use case
Calculate sales by region, expenses by category, or revenue by product.

## 6. Common mistakes
- The criteria range and sum range should align row by row.
- If sum_range is omitted, Excel sums the criteria range.
- Check the selected ranges and criteria.

## 7. Quick revision
`SUMIF` sums using one condition.
