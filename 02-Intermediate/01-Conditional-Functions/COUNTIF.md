# COUNTIF Function

## 1. What is it?
`COUNTIF` counts cells that meet one condition.

## 2. Syntax
`=COUNTIF(range, criteria)`

## 3. Example
Order statuses are in C2:C6. Count Paid orders:
`=COUNTIF(C2:C6,"Paid")`

## 4. Expected result
If three cells contain Paid, the result is **3**.

## 5. Explanation
Excel checks each cell in the range and counts the cells matching the criteria.

## 6. Data analytics use case
Count orders by status, customers by city, or products by category.

## 7. Common mistakes
- Put text criteria in quotation marks.
- Check spelling and extra spaces.
- Select the intended criteria range.

## 8. Quick revision
`COUNTIF` counts using one condition.
