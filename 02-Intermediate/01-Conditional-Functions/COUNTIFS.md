# COUNTIFS Function

## 1. What is it?
`COUNTIFS` counts rows where multiple conditions are all satisfied.

## 2. Syntax
`=COUNTIFS(criteria_range1, criteria1, [criteria_range2, criteria2], ...)`

## 3. Example
Region is in A2:A6 and payment status is in C2:C6. Count Paid orders from East:
`=COUNTIFS(A2:A6,"East",C2:C6,"Paid")`

## 4. Expected result
The number of rows where Region is East AND Status is Paid.

## 5. Data analytics use case
Count paid orders for a region, product category, or reporting period.

## 6. Common mistakes
- Criteria ranges should have the same dimensions.
- COUNTIFS combines conditions with AND logic.
- Check text spelling and extra spaces.

## 7. Quick revision
`COUNTIFS` counts using multiple conditions; all must match.
