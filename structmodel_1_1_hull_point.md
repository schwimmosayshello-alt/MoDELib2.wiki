---

![Diagram](images/structmodel_1_1_hull_point__inherit__graph.jpg)
title: model::HullPoint

---

# model::HullPoint



 [More...](#detailed-description)


`#include <ConvexHull.h>`

Inherits from std::array< double, dim >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[HullPoint](structmodel_1_1_hull_point#function-hullpoint)**() |
| | **[HullPoint](structmodel_1_1_hull_point#function-hullpoint)**(const std::array< double, dim > & p_in, const T *const t_in) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const T *const | **[t](structmodel_1_1_hull_point#variable-t)**  |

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

Updated on 2026-08-04 at 19:20:26 +0000
