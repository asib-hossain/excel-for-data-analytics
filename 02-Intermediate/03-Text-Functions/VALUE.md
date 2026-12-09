# VALUE Function

## 1. What is it?
`VALUE` converts number-like text into a numeric value that Excel can calculate with.

## 2. Syntax
`=VALUE(text)`

## 3. Example
If A2 contains the text `125.75`, enter `=VALUE(A2)`.

## 4. Expected result
**125.75** as a number.

## 5. Data analytics use case
Convert imported numeric text into numbers before calculating totals, averages, or comparisons.

## 6. Common mistakes
- The text must be in a format Excel recognises as a number.
- Decimal and thousands separators depend on regional settings.
- VALUE returns an error when the text cannot be converted.

## 7. Quick revision
`VALUE` converts number-like text into a number.
