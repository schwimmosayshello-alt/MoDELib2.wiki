---

![Diagram](images/structmodel_1_1_polygon2_d__coll__graph.jpg)
title: model::Polygon2D

---

# model::Polygon2D






`#include <Polygon2D.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename PointType \> <br>double | **[area](structmodel_1_1_polygon2_d#function-area)**(const [std::vector](infinite_displacement_8m#function-vector)< PointType > & points) |
| template <typename PointType \> <br>double | **[isLeft](structmodel_1_1_polygon2_d#function-isleft)**(const PointType & P0, const PointType & P1, const PointType & P2) |
| template <typename PointType \> <br>int | **[windingNumber](structmodel_1_1_polygon2_d#function-windingnumber)**(const PointType & P, const [std::vector](infinite_displacement_8m#function-vector)< PointType > & V) |

## Public Functions Documentation

### function area

```cpp
template <typename PointType >
static inline double area(
    const std::vector< PointType > & points
)
```


### function isLeft

```cpp
template <typename PointType >
static inline double isLeft(
    const PointType & P0,
    const PointType & P1,
    const PointType & P2
)
```


### function windingNumber

```cpp
template <typename PointType >
static inline int windingNumber(
    const PointType & P,
    const std::vector< PointType > & V
)
```


-------------------------------

Updated on 2026-07-29 at 15:53:54 +0000
