---

![Diagram](images/structmodel_1_1_lagrange_node__inherit__graph.jpg)
title: model::LagrangeNode

---

# model::LagrangeNode



 [More...](#detailed-description)


`#include <LagrangeNode.h>`

Inherits from std::set< const ElementType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_lagrange_node#variable-dim), 1 > | **[PositionType](structmodel_1_1_lagrange_node#typedef-positiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LagrangeNode](structmodel_1_1_lagrange_node#function-lagrangenode)**(const [PositionType](structmodel_1_1_lagrange_node#typedef-positiontype) & p, const size_t & gid) |
| Eigen::Matrix< double, [dim](structmodel_1_1_lagrange_node#variable-dim), 1 > | **[outNormal](structmodel_1_1_lagrange_node#function-outnormal)**() const |
| Eigen::Matrix< double, [dim](structmodel_1_1_lagrange_node#variable-dim), [dim](structmodel_1_1_lagrange_node#variable-dim) > | **[normalTensor](structmodel_1_1_lagrange_node#function-normaltensor)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_lagrange_node#variable-dim)**  |
| const [PositionType](structmodel_1_1_lagrange_node#typedef-positiontype) | **[P0](structmodel_1_1_lagrange_node#variable-p0)**  |
| const size_t | **[gID](structmodel_1_1_lagrange_node#variable-gid)**  |

## Detailed Description

```cpp
template <typename ElementType >
struct model::LagrangeNode;
```

## Public Types Documentation

### typedef PositionType

```cpp
typedef Eigen::Matrix<double,dim,1> model::LagrangeNode< ElementType >::PositionType;
```


## Public Functions Documentation

### function LagrangeNode

```cpp
inline LagrangeNode(
    const PositionType & p,
    const size_t & gid
)
```


### function outNormal

```cpp
inline Eigen::Matrix< double, dim, 1 > outNormal() const
```


### function normalTensor

```cpp
inline Eigen::Matrix< double, dim, dim > normalTensor() const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =ElementType::dim;
```


### variable P0

```cpp
const PositionType P0;
```


### variable gID

```cpp
const size_t gID;
```


-------------------------------

Updated on 2026-08-12 at 15:55:20 +0000
