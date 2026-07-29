---

![Diagram](images/classmodel_1_1_at_xmax__coll__graph.jpg)
title: model::AtXmax

---

# model::AtXmax



 [More...](#detailed-description)


`#include <AtXmax.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[AtXmax](classmodel_1_1_at_xmax#function-atxmax)**(const FiniteElementType & fe, const double & tol_in =FLT_EPSILON) |
| template <typename NodeType \> <br>bool | **[operator()](classmodel_1_1_at_xmax#function-operator())**(const NodeType & node) const |
| template <int dim\> <br>bool | **[operator()](classmodel_1_1_at_xmax#function-operator())**(const Eigen::Matrix< double, dim, 1 > & P0) const |
| template <typename FiniteElementType ,size_t qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](structmodel_1_1_integration_domain)< FiniteElementType, 1, qOrder, QuadratureRule > | **[boundary](classmodel_1_1_at_xmax#function-boundary)**(const FiniteElementType & fe) |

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

Updated on 2026-07-29 at 15:53:54 +0000
