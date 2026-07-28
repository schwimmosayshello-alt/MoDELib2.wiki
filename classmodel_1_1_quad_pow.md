---
title: model::QuadPow

---

# model::QuadPow



 [More...](#detailed-description)


`#include <QuadPow.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder+1 > | **[uPow](Classes/classmodel_1_1_quad_pow.md#variable-upow)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder > | **[duPow](Classes/classmodel_1_1_quad_pow.md#variable-dupow)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder-1 > | **[dduPow](Classes/classmodel_1_1_quad_pow.md#variable-ddupow)**  |

## Detailed Description

```cpp
template <short unsigned int pOrder,
size_t qOrder,
template< short unsigned int, size_t > class QuadratureRule>
class model::QuadPow;
```

## Public Attributes Documentation

### variable uPow

```cpp
static const Eigen::Matrix< double, Eigen::Dynamic, pOrder+1 > uPow =QuadPow<pOrder,qOrder,QuadratureRule>::uPowFill();
```


### variable duPow

```cpp
static const Eigen::Matrix< double, Eigen::Dynamic, pOrder > duPow =QuadPow<pOrder,qOrder,QuadratureRule>::duPowFill();
```


### variable dduPow

```cpp
static const Eigen::Matrix< double, Eigen::Dynamic, pOrder-1 > dduPow =QuadPow<pOrder,qOrder,QuadratureRule>::dduPowFill();
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000