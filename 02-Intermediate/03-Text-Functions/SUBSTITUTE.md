# SUBSTITUTE Function

## 1. What is it?
`SUBSTITUTE` replaces matching text with new text.

## 2. Syntax
`=SUBSTITUTE(text, old_text, new_text, [instance_num])`

## 3. Example
If A2 contains `BD-2026-015`, replace hyphens with slashes:
`=SUBSTITUTE(A2,"-","/")`

## 4. Expected result
`BD/2026/015`

## 5. Explanation
If instance_num is omitted, every occurrence is replaced. If supplied, only that occurrence is replaced.

## 6. Data analytics use case
Standardise labels, replace unwanted characters, or clean imported codes.

## 7. Common mistakes
SUBSTITUTE matches text, not character positions. Use REPLACE when you need to replace text based on position.

## 8. Quick revision
`SUBSTITUTE` replaces matching text.
