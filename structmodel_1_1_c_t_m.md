---

![Diagram](images/structmodel_1_1_c_t_m__coll__graph.jpg)
title: model::CTM

---

# model::CTM






`#include <CTM.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[binomial](structmodel_1_1_c_t_m#function-binomial)**(int N, int k) |
| constexpr int | **[factorial](structmodel_1_1_c_t_m#function-factorial)**(int n) |
| constexpr size_t | **[gcd](structmodel_1_1_c_t_m#function-gcd)**(size_t A, size_t B) |
| constexpr int | **[pow](structmodel_1_1_c_t_m#function-pow)**(int x, int n)<br>[A](class_a) compile-time implementation of the power function.  |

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


[A](class_a) compile-time implementation of the factorial function 


### function gcd

```cpp
static inline constexpr size_t gcd(
    size_t A,
    size_t B
)
```


\bief [A](class_a) compile-time calculation of the Greater Common Divisors (gcd).


### function pow

```cpp
static inline constexpr int pow(
    int x,
    int n
)
```

[A](class_a) compile-time implementation of the power function. 

-------------------------------

Updated on 2026-07-29 at 15:48:49 +0000
