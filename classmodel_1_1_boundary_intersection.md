---

![Diagram](images/classmodel_1_1_boundary_intersection__coll__graph.jpg)
title: model::BoundaryIntersection

---

# model::BoundaryIntersection



 [More...](#detailed-description)


`#include <BoundaryIntersection.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[BoundaryIntersection](classmodel_1_1_boundary_intersection#function-boundaryintersection)**(const FiniteElementType & fe) |
| template <typename NodeType \> <br>bool | **[operator()](classmodel_1_1_boundary_intersection#function-operator())**(const NodeType & node) const |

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

Updated on 2026-07-29 at 15:48:48 +0000
