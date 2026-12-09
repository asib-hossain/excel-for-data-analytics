# FIND Function

## 1. What is it?
`FIND` returns the character position where one text string begins inside another. It is case-sensitive.

## 2. Syntax
`=FIND(find_text, within_text, [start_num])`

## 3. Example
If A2 contains `DHK-1025`, find the hyphen:
`=FIND("-",A2)`

## 4. Expected result
**4**, because the hyphen is the fourth character.

## 5. Data analytics use case
Find separators in product codes, transaction IDs, or structured text before extracting part of the text.

## 6. Common mistakes
- FIND is case-sensitive.
- It returns #VALUE! if the text is not found.
- It returns a position, not the character itself.

## 7. Quick revision
`FIND` locates text and returns its position.
