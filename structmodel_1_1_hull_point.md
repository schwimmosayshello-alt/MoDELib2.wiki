---
title: model::HullPoint

---

# model::HullPoint



 [More...](#detailed-description)


`#include <ConvexHull.h>`

Inherits from std::array< double, dim >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[HullPoint](Classes/structmodel_1_1_hull_point.md#function-hullpoint)**() |
| | **[HullPoint](Classes/structmodel_1_1_hull_point.md#function-hullpoint)**(const std::array< double, dim > & p_in, const T *const t_in) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const T *const | **[t](Classes/structmodel_1_1_hull_point.md#variable-t)**  |

## Detailed Description

```cpp
template <int dim,
typename T >
struct model::HullPoint;
```

## Public Functions Documentation

### function HullPoint

```cpp
inline HullPoint()
```


### function HullPoint

```cpp
inline HullPoint(
    const std::array< double, dim > & p_in,
    const T *const t_in
)
```


## Public Attributes Documentation

### variable t

```cpp
const T *const t;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000