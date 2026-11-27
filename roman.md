# 12. Integer to Roman

Seven symbols represent Roman numerals with the following values:

| Symbol | Value |
|--------|-------|
| I | 1 |
| V | 5 |
| X | 10 |
| L | 50 |
| C | 100 |
| D | 500 |
| M | 1000 |

Roman numerals are formed by converting place values from highest to lowest. Use these rules:

1. If a place value does **not** start with 4 or 9, choose the symbol with the largest value that can be subtracted from the remaining number, append it to the result, subtract its value, and continue with the remainder.
2. If a place value **starts with 4 or 9**, use **subtractive notation**: one symbol subtracted from a larger one (e.g. 4 = 5 (V) − 1 (I) → **IV**; 9 = 10 (X) − 1 (I) → **IX**). Only these subtractive forms are allowed: **IV**, **IX**, **XL**, **XC**, **CD**, **CM** (for 4, 9, 40, 90, 400, 900).
3. Only powers of ten (**I**, **X**, **C**, **M**) may be repeated at most **three** times for multiples of 10. You cannot repeat **V**, **L**, or **D**. If four of the same symbol would be needed, use subtractive notation instead.

Given an integer, convert it to a Roman numeral.

---

## Example 1

**Input:** `num = 3749`  

**Output:** `"MMMDCCXLIX"`

**Explanation:**

- 3000 = **MMM** (1000 + 1000 + 1000)
- 700 = **DCC** (500 + 100 + 100)
- 40 = **XL** (50 − 10)
- 9 = **IX** (10 − 1)

*Note: 49 is not “50 (L) − 1 (I)” because conversion is based on **decimal place values**.*

---

## Example 2

**Input:** `num = 58`  

**Output:** `"LVIII"`

**Explanation:**

- 50 = **L**
- 8 = **VIII**

---

## Example 3

**Input:** `num = 1994`  

**Output:** `"MCMXCIV"`

**Explanation:**

- 1000 = **M**
- 900 = **CM**
- 90 = **XC**
- 4 = **IV**

---

## Constraints

- `1 <= num <= 3999`

### Optional
- The solution must have O(1) time complexity (with respect to num; the input size is bounded by the constraint above).
