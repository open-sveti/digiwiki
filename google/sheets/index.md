---
title: Google Sheets
---

|                       |                 |
| --------------------- | --------------- |
| <code>Ctrl + `</code> | toggle formulas |

### Last text value in a column (e.g., Column A):

```
=LOOKUP(REPT("z",255),A:A)
```

`REPT("z",255)` creates a very long string of `z`s, which is alphabetically after any typical text string. `LOOKUP` will find the last text value.

### Google Sheets shortcuts of the day (macOS)

Select row: Shift + Space
Insert row: Option + Cmd + Plus

Instant row insert: Shift + Space + Space, then Option + Cmd + Plus ￼🤯

### 🔻 Performance issue in Google Sheets

Using MATCH() inside Pivot table filters

Workaround: FILTER() the data before passing to Pivot table

### 🐞 Bug in Google Sheets

VALUE() function cannot parse long numbers, i.e:

=VALUE("1111111111111111") -- returns the error

### 🪲 UX Defect in Google Sheets

Omitting `is_ascending` argument will break SORT() function to work as expected

### 🪲 UX Defect in Google Sheets

QUERY() inside ARRAYFORMULA() not throwing any errors, however NOT SUPPORTED at all

### 🐞 Bug in Google Sheets

FILTER(..., ISBETWEEN(...) ) does not work well with Pivot table data

Workaround: use `>=` and `<=` combo instead of ISBETWEEN()

### 🐞 Bug in Google Sheets

COUNTIF() does not work well with string criterions starting with "<"

Workaround: prepend criterion with "="&

