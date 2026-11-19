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

| Bug | The line | Why it is wrong (your words) | Your fix |
| :--- | :--- | :--- | :--- |
| 1 | `String _brand;` and `int _battery;` | Non-nullable fields must be given an initial value when declared. | Changed to `String _brand = '';` and `int _battery = 0;` |
| 2 | `SmartPhone (String brand, int battery, String system) {` | The child constructor did not call the parent constructor to initialize `_brand` and `_battery`. | Added `: super(brand, battery)` |
| 3 | `String system = '';` (used as `_system`) | The field was declared without an underscore (`system`), while the constructor and `restart()` used `_system`. | Renamed the field to `String _system = '';` |
| 4 | `@override` above `void restart()` | `@override` can only be used if the parent class (`Phone`) already has a `restart()` method. | Removed `@override` |
| 5 | `p.battery = 100;` and `print(p.battery());` | `battery` had no setter to assign `100`, and `battery` is a getter so it should not be called with `()`. | Added a `battery` setter (accepting `0` to `100`) and changed `p.battery()` to `p.battery` |
| Not a bug | `Phone p = new Phone ('Tecno', 50);` | Why is this line fine? Using the `new` keyword is optional in Dart; it looks unusual in modern Dart, but it is valid syntax. | (none) |

## Part 5
My prediction:
It will print:
```text
1
5
```

Why:
- For `Bag a`: `a.add()` increases `_items` from `0` to `1`. Then `a.items = -5` is ignored because the setter only accepts values `>= 0`. So `print(a.items)` prints `1`.
- For `BigBag b`: `b.add()` overrides `add()` and calls `super.add()` twice, adding `2` each time. Calling `b.add()` twice makes `_items` equal to `4`. Then `b.items = b.items + 1` sets `_items` to `5` (`5 >= 0` is valid). So `print(b.items)` prints `5`.

Real output:
```text
1
5
```

Was I right?
Yes, my prediction was completely right.