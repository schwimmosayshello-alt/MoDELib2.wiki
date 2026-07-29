---

![Diagram](images/structmodel_1_1_lattice_g_c_d__coll__graph.jpg)
title: model::LatticeGCD

---

# model::LatticeGCD



 [More...](#detailed-description)


`#include <LatticeGCD.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](structmodel_1_1_lattice_g_c_d#typedef-vectordimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| long int | **[gcd](structmodel_1_1_lattice_g_c_d#function-gcd)**(const long int & a, const long int & b) |
| long int | **[gcd](structmodel_1_1_lattice_g_c_d#function-gcd)**(const long int & a, const long int & b, const long int & c) |
| long int | **[gcd](structmodel_1_1_lattice_g_c_d#function-gcd)**(const [VectorDimI](structmodel_1_1_lattice_g_c_d#typedef-vectordimi) & v) |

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

Updated on 2026-07-29 at 15:38:56 +0000
