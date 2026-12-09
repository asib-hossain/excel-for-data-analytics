# SUMIFS Function

## 1. What is it?
`SUMIFS` adds values that meet multiple conditions.

## 2. Syntax
`=SUMIFS(sum_range, criteria_range1, criteria1, [criteria_range2, criteria2], ...)`

**Remember:** SUMIFS starts with sum_range. This differs from SUMIF.

## 3. Example
Regions are in A2:A6, sales in B2:B6, and payment statuses in C2:C6. Calculate paid sales for East:
`=SUMIFS(B2:B6,A2:A6,"East",C2:C6,"Paid")`

## 4. Expected result
The total sales for rows where Region is East AND Status is Paid.

## 5. Data analytics use case
Calculate paid sales by region, product revenue by month, or departmental expenses.

## 6. Common mistakes
- Put sum_range first.
- Criteria ranges should have matching dimensions.
- SUMIFS uses AND logic between conditions.

## 7. Quick revision
`SUMIFS` sums using multiple conditions.
