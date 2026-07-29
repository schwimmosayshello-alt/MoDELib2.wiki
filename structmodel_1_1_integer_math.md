---

![Diagram](images/structmodel_1_1_integer_math__coll__graph.jpg)
title: model::IntegerMath

---

# model::IntegerMath



 [More...](#detailed-description)


`#include <IntegerMath.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| IntScalarType | **[sgn](structmodel_1_1_integer_math#function-sgn)**(const IntScalarType & a) |
| IntScalarType | **[gcd](structmodel_1_1_integer_math#function-gcd)**(const IntScalarType & a, const IntScalarType & b) |
| template <typename ArrayType \> <br>IntScalarType | **[gcd](structmodel_1_1_integer_math#function-gcd)**(const ArrayType & a) |
| IntScalarType | **[lcm](structmodel_1_1_integer_math#function-lcm)**(const IntScalarType & a, const IntScalarType & b) |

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

Updated on 2026-07-29 at 15:56:19 +0000
