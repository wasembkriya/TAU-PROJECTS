# Car Garage (MATLAB OOP)

**Course:** MATLAB and Data Structures, Tel Aviv University <!-- TODO: exact course name and number -->
**Written:** by hand in early 2024, without AI tools

A small class hierarchy in MATLAB that models cars going through a repair garage. `car` is a handle class with a number, an owner and a price list of faults. `broken_car` inherits from it, matches its faults to repair prices and starts as `pending`. Calling `fix()` marks it as `handled` and returns a `fixed_car`, whose `bill` is the total of the repair prices.

## Files

| File | Contents |
| --- | --- |
| `car.m` | Base class (`< handle`) and the fault price list |
| `broken_car.m` | Subclass: faults, prices, status, and `fix()` |
| `fixed_car.m` | Subclass: the final bill |

## Tools

MATLAB (`classdef`, inheritance, handle classes)

## How to run

From this folder in MATLAB:

```matlab
c = car(1234, 'Dana');
b = broken_car(c, {'flat tire', 'a/c'});
f = b.fix();
f.bill
```
