---
title: model::IntegerMath

---

# model::IntegerMath



 [More...](#detailed-description)


`#include <IntegerMath.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| IntScalarType | **[sgn](Classes/structmodel_1_1_integer_math.md#function-sgn)**(const IntScalarType & a) |
| IntScalarType | **[gcd](Classes/structmodel_1_1_integer_math.md#function-gcd)**(const IntScalarType & a, const IntScalarType & b) |
| template <typename ArrayType \> <br>IntScalarType | **[gcd](Classes/structmodel_1_1_integer_math.md#function-gcd)**(const ArrayType & a) |
| IntScalarType | **[lcm](Classes/structmodel_1_1_integer_math.md#function-lcm)**(const IntScalarType & a, const IntScalarType & b) |

## Detailed Description

```cpp
template <typename IntScalarType >
struct model::IntegerMath;
```

## Public Functions Documentation

### function sgn

```cpp
static inline IntScalarType sgn(
    const IntScalarType & a
)
```


### function gcd

```cpp
static inline IntScalarType gcd(
    const IntScalarType & a,
    const IntScalarType & b
)
```


### function gcd

```cpp
template <typename ArrayType >
static inline IntScalarType gcd(
    const ArrayType & a
)
```


### function lcm

```cpp
static inline IntScalarType lcm(
    const IntScalarType & a,
    const IntScalarType & b
)
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000