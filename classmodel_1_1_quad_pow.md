---

![Diagram](images/classmodel_1_1_quad_pow__coll__graph.jpg)
title: model::QuadPow

---

# model::QuadPow



 [More...](#detailed-description)


`#include <QuadPow.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder+1 > | **[uPow](classmodel_1_1_quad_pow#variable-upow)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder > | **[duPow](classmodel_1_1_quad_pow#variable-dupow)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder-1 > | **[dduPow](classmodel_1_1_quad_pow#variable-ddupow)**  |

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

Updated on 2026-07-29 at 15:56:19 +0000
