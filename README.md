# Dart OOP Assignment: Kigali Bus Card

**Name:** Ishimwe Promesse
**Student ID:** 26022

## My numbers
D = 22
L = 2
Starting balance = 1220 RWF
Bus fare = 222 RWF
Student discount = 12%

## Output of main.dart
```text
Error: name too short
Owner: Ama | Balance: 1000 RWF
Owner: Ishimwe Promesse | Balance: 1000 RWF
Error: top-up must be 500 to 50000 RWF
Topped up 2000 RWF
Paid 222 RWF
Paid 222 RWF
Owner: Ishimwe Promesse | Balance: 2556 RWF
Student discount: 26 RWF
Paid 196 RWF
Owner: Ishimwe Promesse | Balance: 1024 RWF
Student card: 12% off
```

## Part 1: Why no setter for balance?
Because allowing direct modification of `_balance` through a public setter would break security and business rules (anyone could set their balance to any amount without paying). Instead, `_balance` should only change through controlled methods like `topUp()` (which checks the 500–50000 RWF limit) and `pay()` (which checks if there is enough balance).

## Part 2: What does ~/ do?
The `~/` operator performs **integer division** (truncating division): it divides two numbers and drops the decimal part, returning an `int` instead of a `double`.
- `print(237 * 17 / 100);` outputs `40.29` (a `double` with decimals).
- `print(237 * 17 ~/ 100);` outputs `40` (an `int` with the `.29` truncated).
This is needed because `_balance` and `fare` are `int` values in Dart.

## Part 4: Bug table

## Part 5
My prediction:

Real output:

Was I right?