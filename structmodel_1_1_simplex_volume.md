---
title: model::SimplexVolume

---

# model::SimplexVolume



 [More...](#detailed-description)


`#include <SimplexVolume.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, dim, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nVertices-1 > | **[edgeMatrix](Classes/structmodel_1_1_simplex_volume.md#function-edgematrix)**(const Eigen::Matrix< double, dim, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nVertices > & posM) |
| double | **[volume](Classes/structmodel_1_1_simplex_volume.md#function-volume)**(const Eigen::Matrix< double, dim, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nVertices > & posM) |

## Detailed Description

```cpp
template <short int dim,
short int order>
struct model::SimplexVolume;
```

## Public Functions Documentation

### function edgeMatrix

```cpp
static inline Eigen::Matrix< double, dim, SimplexTraits< dim, order >::nVertices-1 > edgeMatrix(
    const Eigen::Matrix< double, dim, SimplexTraits< dim, order >::nVertices > & posM
)
```


### function volume

```cpp
static inline double volume(
    const Eigen::Matrix< double, dim, SimplexTraits< dim, order >::nVertices > & posM
)
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000