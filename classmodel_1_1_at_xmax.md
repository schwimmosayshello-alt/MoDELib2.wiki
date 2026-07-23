---
title: model::AtXmax

---

# model::AtXmax



 [More...](#detailed-description)


`#include <AtXmax.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[AtXmax](Classes/classmodel_1_1_at_xmax.md#function-atxmax)**(const FiniteElementType & fe, const double & tol_in =FLT_EPSILON) |
| template <typename NodeType \> <br>bool | **[operator()](Classes/classmodel_1_1_at_xmax.md#function-operator())**(const NodeType & node) const |
| template <int dim\> <br>bool | **[operator()](Classes/classmodel_1_1_at_xmax.md#function-operator())**(const Eigen::Matrix< double, dim, 1 > & P0) const |
| template <typename FiniteElementType ,size_t qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](Classes/structmodel_1_1_integration_domain.md)< FiniteElementType, 1, qOrder, QuadratureRule > | **[boundary](Classes/classmodel_1_1_at_xmax.md#function-boundary)**(const FiniteElementType & fe) |

## Detailed Description

```cpp
template <int i>
class model::AtXmax;
```

## Public Functions Documentation

### function AtXmax

```cpp
template <typename FiniteElementType >
inline AtXmax(
    const FiniteElementType & fe,
    const double & tol_in =FLT_EPSILON
)
```


### function operator()

```cpp
template <typename NodeType >
inline bool operator()(
    const NodeType & node
) const
```


### function operator()

```cpp
template <int dim>
inline bool operator()(
    const Eigen::Matrix< double, dim, 1 > & P0
) const
```


### function boundary

```cpp
template <typename FiniteElementType ,
size_t qOrder,
template< short unsigned int, size_t > class QuadratureRule>
static inline IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule > boundary(
    const FiniteElementType & fe
)
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000