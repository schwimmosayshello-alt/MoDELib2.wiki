---
title: model::BoundaryIntersection

---

# model::BoundaryIntersection



 [More...](#detailed-description)


`#include <BoundaryIntersection.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[BoundaryIntersection](Classes/classmodel_1_1_boundary_intersection.md#function-boundaryintersection)**(const FiniteElementType & fe) |
| template <typename NodeType \> <br>bool | **[operator()](Classes/classmodel_1_1_boundary_intersection.md#function-operator())**(const NodeType & node) const |

## Detailed Description

```cpp
template <typename A ,
typename B >
class model::BoundaryIntersection;
```

## Public Functions Documentation

### function BoundaryIntersection

```cpp
template <typename FiniteElementType >
inline BoundaryIntersection(
    const FiniteElementType & fe
)
```


### function operator()

```cpp
template <typename NodeType >
inline bool operator()(
    const NodeType & node
) const
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000