# Day 1 · Expense tracker

**26 December 2026**

My first Python Lab project: ask for an item, its unit price, the shop, and quantity, then print a receipt with the total cost.

## Run it

```sh
python3 main.py
```

## What I learned
- Variables store the user's answers, and `input()` returns a string.
- `int()` converts numeric text into an integer for arithmetic.
- `print()` accepts multiple values and adds spaces.
- `input()` takes a single prompt. After getting a `TypeError` from passing several arguments, I learned to use f-strings to put variables inside the prompt.
- Multiplying quantity by price produces the total.

## Example from my run

For a unit price of 500 rupees and quantity 7, the program displayed a total of 3500 rupees.

## Current limitations

This is the first version: it handles one purchase and whole-number prices, and does not validate invalid inputs or save data. I'll improve those as I learn more.
