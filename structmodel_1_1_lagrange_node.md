---
title: model::LagrangeNode

---

# model::LagrangeNode



 [More...](#detailed-description)


`#include <LagrangeNode.h>`

Inherits from std::set< const ElementType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_lagrange_node.md#variable-dim), 1 > | **[PositionType](Classes/structmodel_1_1_lagrange_node.md#typedef-positiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LagrangeNode](Classes/structmodel_1_1_lagrange_node.md#function-lagrangenode)**(const [PositionType](Classes/structmodel_1_1_lagrange_node.md#typedef-positiontype) & p, const size_t & gid) |
| Eigen::Matrix< double, [dim](Classes/structmodel_1_1_lagrange_node.md#variable-dim), 1 > | **[outNormal](Classes/structmodel_1_1_lagrange_node.md#function-outnormal)**() const |
| Eigen::Matrix< double, [dim](Classes/structmodel_1_1_lagrange_node.md#variable-dim), [dim](Classes/structmodel_1_1_lagrange_node.md#variable-dim) > | **[normalTensor](Classes/structmodel_1_1_lagrange_node.md#function-normaltensor)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_lagrange_node.md#variable-dim)**  |
| const [PositionType](Classes/structmodel_1_1_lagrange_node.md#typedef-positiontype) | **[P0](Classes/structmodel_1_1_lagrange_node.md#variable-p0)**  |
| const size_t | **[gID](Classes/structmodel_1_1_lagrange_node.md#variable-gid)**  |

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

Updated on 2026-07-28 at 14:46:03 +0000