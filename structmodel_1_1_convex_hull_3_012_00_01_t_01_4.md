---

![Diagram](images/structmodel_1_1_convex_hull_3_012_00_01_t_01_4__inherit__graph.jpg)
title: model::ConvexHull< 2, T >

---

# model::ConvexHull< 2, T >



 [More...](#detailed-description)


`#include <ConvexHull.h>`

Inherits from std::set< HullPoint< 2, T > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [HullPoint](structmodel_1_1_hull_point)< 2, T > | **[HullPointType](structmodel_1_1_convex_hull_3_012_00_01_t_01_4#typedef-hullpointtype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [HullPointType](structmodel_1_1_convex_hull_3_012_00_01_t_01_4#typedef-hullpointtype) > | **[HullPointContainerType](structmodel_1_1_convex_hull_3_012_00_01_t_01_4#typedef-hullpointcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [HullPointContainerType](structmodel_1_1_convex_hull_3_012_00_01_t_01_4#typedef-hullpointcontainertype) | **[getPoints](structmodel_1_1_convex_hull_3_012_00_01_t_01_4#function-getpoints)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_convex_hull_3_012_00_01_t_01_4#variable-dim)**  |
| constexpr double | **[tol](structmodel_1_1_convex_hull_3_012_00_01_t_01_4#variable-tol)**  |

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

Updated on 2026-08-04 at 19:58:17 +0000
