---
title: model::MidPlane

---

# model::MidPlane



 [More...](#detailed-description)


`#include <MidPlane.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[MidPlane](Classes/classmodel_1_1_mid_plane.md#function-midplane)**(const FiniteElementType & fe, const double & tol_in =FLT_EPSILON) |
| template <typename NodeType \> <br>bool | **[operator()](Classes/classmodel_1_1_mid_plane.md#function-operator())**(const NodeType & node) const |

## Detailed Description

```cpp
template <int i>
class model::MidPlane;
```

## Public Functions Documentation

### function MidPlane

```cpp
template <typename FiniteElementType >
inline MidPlane(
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


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000