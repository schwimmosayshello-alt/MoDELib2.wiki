---
title: model::CTM

---

# model::CTM






`#include <CTM.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[binomial](Classes/structmodel_1_1_c_t_m.md#function-binomial)**(int N, int k) |
| constexpr int | **[factorial](Classes/structmodel_1_1_c_t_m.md#function-factorial)**(int n) |
| constexpr size_t | **[gcd](Classes/structmodel_1_1_c_t_m.md#function-gcd)**(size_t A, size_t B) |
| constexpr int | **[pow](Classes/structmodel_1_1_c_t_m.md#function-pow)**(int x, int n)<br>[A](Classes/class_a.md) compile-time implementation of the power function.  |

## Public Functions Documentation

### function binomial

```cpp
static inline constexpr int binomial(
    int N,
    int k
)
```


### function factorial

```cpp
static inline constexpr int factorial(
    int n
)
```


[A](Classes/class_a.md) compile-time implementation of the factorial function 


### function gcd

```cpp
static inline constexpr size_t gcd(
    size_t A,
    size_t B
)
```


\bief [A](Classes/class_a.md) compile-time calculation of the Greater Common Divisors (gcd).


### function pow

```cpp
static inline constexpr int pow(
    int x,
    int n
)
```

[A](Classes/class_a.md) compile-time implementation of the power function. 

-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000