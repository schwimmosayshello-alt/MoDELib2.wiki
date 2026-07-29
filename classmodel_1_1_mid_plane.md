---

![Diagram](images/classmodel_1_1_mid_plane__coll__graph.jpg)
title: model::MidPlane

---

# model::MidPlane



 [More...](#detailed-description)


`#include <MidPlane.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[MidPlane](classmodel_1_1_mid_plane#function-midplane)**(const FiniteElementType & fe, const double & tol_in =FLT_EPSILON) |
| template <typename NodeType \> <br>bool | **[operator()](classmodel_1_1_mid_plane#function-operator())**(const NodeType & node) const |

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

Updated on 2026-07-29 at 15:53:54 +0000
