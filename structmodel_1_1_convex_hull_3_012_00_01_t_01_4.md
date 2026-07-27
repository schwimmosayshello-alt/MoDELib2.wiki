---
title: model::ConvexHull< 2, T >

---

# model::ConvexHull< 2, T >



 [More...](#detailed-description)


`#include <ConvexHull.h>`

Inherits from std::set< HullPoint< 2, T > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [HullPoint](Classes/structmodel_1_1_hull_point.md)< 2, T > | **[HullPointType](Classes/structmodel_1_1_convex_hull_3_012_00_01_t_01_4.md#typedef-hullpointtype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [HullPointType](Classes/structmodel_1_1_convex_hull_3_012_00_01_t_01_4.md#typedef-hullpointtype) > | **[HullPointContainerType](Classes/structmodel_1_1_convex_hull_3_012_00_01_t_01_4.md#typedef-hullpointcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [HullPointContainerType](Classes/structmodel_1_1_convex_hull_3_012_00_01_t_01_4.md#typedef-hullpointcontainertype) | **[getPoints](Classes/structmodel_1_1_convex_hull_3_012_00_01_t_01_4.md#function-getpoints)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_convex_hull_3_012_00_01_t_01_4.md#variable-dim)**  |
| constexpr double | **[tol](Classes/structmodel_1_1_convex_hull_3_012_00_01_t_01_4.md#variable-tol)**  |

## Detailed Description

```cpp
template <typename T >
struct model::ConvexHull< 2, T >;
```

## Public Types Documentation

### typedef HullPointType

```cpp
typedef HullPoint<2,T> model::ConvexHull< 2, T >::HullPointType;
```


Constructs the Convex-Hull of a planar set of points algorithm adapted from [https://en.wikibooks.org/wiki/Algorithm_Implementation/Geometry/Convex_hull/Monotone_chain](https://en.wikibooks.org/wiki/Algorithm_Implementation/Geometry/Convex_hull/Monotone_chain)


### typedef HullPointContainerType

```cpp
typedef std::vector<HullPointType> model::ConvexHull< 2, T >::HullPointContainerType;
```


## Public Functions Documentation

### function getPoints

```cpp
inline HullPointContainerType getPoints()
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =2;
```


### variable tol

```cpp
static constexpr double tol =FLT_EPSILON;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000