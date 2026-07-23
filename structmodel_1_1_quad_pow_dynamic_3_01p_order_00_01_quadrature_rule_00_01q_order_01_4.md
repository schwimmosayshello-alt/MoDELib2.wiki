---
title: model::QuadPowDynamic< pOrder, QuadratureRule, qOrder >

---

# model::QuadPowDynamic< pOrder, QuadratureRule, qOrder >



 [More...](#detailed-description)


`#include <QuadPowDynamic.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder+1 > & | **[uPow](Classes/structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_01_4.md#function-upow)**(const int & N) |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder > & | **[duPow](Classes/structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_01_4.md#function-dupow)**(const int & N) |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder-1 > & | **[dduPow](Classes/structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_01_4.md#function-ddupow)**(const int & N) |

## Detailed Description

```cpp
template <short unsigned int pOrder,
template< short unsigned int, size_t > class QuadratureRule,
size_t qOrder>
struct model::QuadPowDynamic< pOrder, QuadratureRule, qOrder >;
```

## Public Functions Documentation

### function uPow

```cpp
static inline const Eigen::Matrix< double, Eigen::Dynamic, pOrder+1 > & uPow(
    const int & N
)
```


### function duPow

```cpp
static inline const Eigen::Matrix< double, Eigen::Dynamic, pOrder > & duPow(
    const int & N
)
```


### function dduPow

```cpp
static inline const Eigen::Matrix< double, Eigen::Dynamic, pOrder-1 > & dduPow(
    const int & N
)
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000