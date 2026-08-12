---

![Diagram](images/structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_00_01other_orders_8_8_8_01_4__inherit__graph.jpg)
title: model::QuadPowDynamic< pOrder, QuadratureRule, qOrder, otherOrders... >

---

# model::QuadPowDynamic< pOrder, QuadratureRule, qOrder, otherOrders... >



 [More...](#detailed-description)


`#include <QuadPowDynamic.h>`

Inherits from [model::QuadPowDynamic< pOrder, QuadratureRule, otherOrders... >](structmodel_1_1_quad_pow_dynamic)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder+1 > & | **[uPow](structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_00_01other_orders_8_8_8_01_4#function-upow)**(const int & N) |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder > & | **[duPow](structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_00_01other_orders_8_8_8_01_4#function-dupow)**(const int & N) |
| const Eigen::Matrix< double, Eigen::Dynamic, pOrder-1 > & | **[dduPow](structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_00_01other_orders_8_8_8_01_4#function-ddupow)**(const int & N) |
| int | **[lowerOrder](structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_00_01other_orders_8_8_8_01_4#function-lowerorder)**(const int & k) |
| int | **[lowerOrder](structmodel_1_1_quad_pow_dynamic_3_01p_order_00_01_quadrature_rule_00_01q_order_00_01other_orders_8_8_8_01_4#function-lowerorder)**(const double & d) |

## Detailed Description

```cpp
template <short unsigned int pOrder,
template< short unsigned int, size_t > class QuadratureRule,
size_t qOrder,
size_t... otherOrders>
struct model::QuadPowDynamic< pOrder, QuadratureRule, qOrder, otherOrders... >;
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


### function lowerOrder

```cpp
static inline int lowerOrder(
    const int & k
)
```


### function lowerOrder

```cpp
static inline int lowerOrder(
    const double & d
)
```


-------------------------------

Updated on 2026-08-12 at 16:12:46 +0000
