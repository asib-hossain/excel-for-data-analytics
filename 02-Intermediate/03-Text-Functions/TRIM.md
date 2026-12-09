# TRIM Function

## 1. What is it?
`TRIM` removes leading and trailing ordinary spaces and reduces repeated spaces between words to single spaces.

## 2. Syntax
`=TRIM(text)`

## 3. Example
If A2 contains extra spaces around and between words, enter `=TRIM(A2)`.

## 4. Expected result
Text is returned without leading/trailing extra spaces and with single spaces between words.

## 5. Data analytics use case
Clean imported customer names, city names, and category labels before matching or grouping data.

## 6. Common mistakes
TRIM removes ordinary spaces (ASCII 32), but may not remove non-breaking spaces copied from web data. SUBSTITUTE with CHAR(160) can help.

## 7. Quick revision
`TRIM` cleans extra ordinary spaces.
