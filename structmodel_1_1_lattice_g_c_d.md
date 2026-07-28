---
title: model::LatticeGCD

---

# model::LatticeGCD



 [More...](#detailed-description)


`#include <LatticeGCD.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_lattice_g_c_d.md#typedef-vectordimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| long int | **[gcd](Classes/structmodel_1_1_lattice_g_c_d.md#function-gcd)**(const long int & a, const long int & b) |
| long int | **[gcd](Classes/structmodel_1_1_lattice_g_c_d.md#function-gcd)**(const long int & a, const long int & b, const long int & c) |
| long int | **[gcd](Classes/structmodel_1_1_lattice_g_c_d.md#function-gcd)**(const [VectorDimI](Classes/structmodel_1_1_lattice_g_c_d.md#typedef-vectordimi) & v) |

## Detailed Description

```cpp
template <int dim>
struct model::LatticeGCD;
```

## Public Types Documentation

### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,dim,1> model::LatticeGCD< dim >::VectorDimI;
```


## Public Functions Documentation

### function gcd

```cpp
static long int gcd(
    const long int & a,
    const long int & b
)
```


### function gcd

```cpp
static long int gcd(
    const long int & a,
    const long int & b,
    const long int & c
)
```


### function gcd

```cpp
static long int gcd(
    const VectorDimI & v
)
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000