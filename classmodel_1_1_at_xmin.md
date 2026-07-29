---

![Diagram](images/classmodel_1_1_at_xmin__coll__graph.jpg)
title: model::AtXmin

---

# model::AtXmin



 [More...](#detailed-description)


`#include <AtXmin.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[AtXmin](classmodel_1_1_at_xmin#function-atxmin)**(const FiniteElementType & fe, const double & tol_in =FLT_EPSILON) |
| template <typename NodeType \> <br>bool | **[operator()](classmodel_1_1_at_xmin#function-operator())**(const NodeType & node) const |
| template <int dim\> <br>bool | **[operator()](classmodel_1_1_at_xmin#function-operator())**(const Eigen::Matrix< double, dim, 1 > & P0) const |
| template <typename FiniteElementType ,size_t qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](structmodel_1_1_integration_domain)< FiniteElementType, 1, qOrder, QuadratureRule > | **[boundary](classmodel_1_1_at_xmin#function-boundary)**(const FiniteElementType & fe) |

## Detailed Description

```cpp
template <int i>
class model::AtXmin;
```

## Public Functions Documentation

### function AtXmin

```cpp
template <typename FiniteElementType >
inline AtXmin(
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

Updated on 2026-07-29 at 15:53:54 +0000
