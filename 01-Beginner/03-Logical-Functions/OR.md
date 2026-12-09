# OR Function

## 1. What is it?
`OR` returns TRUE when at least one condition is TRUE.

## 2. Syntax
`=OR(logical1, [logical2], ...)`

## 3. Example
Flag a transaction when its region is East or its amount is at least 5,000:
`=OR(A2="East",B2>=5000)`

## 4. Expected result
TRUE if either condition (or both) is TRUE. Otherwise, FALSE.

## 5. Data analytics use case
Flag records that meet any one of several conditions.

## 6. Common mistakes
OR needs at least one TRUE condition; AND needs every condition to be TRUE.

## 7. Quick revision
`OR` means at least one condition must be TRUE.
