# IF Function

## 1. What is it?
`IF` checks a condition and returns one result when it is TRUE and another when it is FALSE.

## 2. Syntax
`=IF(logical_test, value_if_true, value_if_false)`

## 3. Example
A student's score is in B2. Enter `=IF(B2>=40,"Pass","Fail")`.

## 4. Expected result
If B2 is 55, Excel returns **Pass**. If B2 is 30, it returns **Fail**.

## 5. Explanation
B2>=40 is the condition. Excel returns Pass when it is TRUE and Fail when it is FALSE.

## 6. Data analytics use case
Classify sales targets as Met/Not Met, orders as High/Low, or customers into categories.

## 7. Common mistakes
- Text results need quotation marks.
- Check that the comparison operator matches the requirement.
- Make sure the condition references the correct cell.

## 8. Quick revision
`IF` checks a condition and chooses one of two results.
