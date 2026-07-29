---

![Diagram](images/structmodel_1_1_simplex_volume__coll__graph.jpg)
title: model::SimplexVolume

---

# model::SimplexVolume



 [More...](#detailed-description)


`#include <SimplexVolume.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, dim, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nVertices-1 > | **[edgeMatrix](structmodel_1_1_simplex_volume#function-edgematrix)**(const Eigen::Matrix< double, dim, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nVertices > & posM) |
| double | **[volume](structmodel_1_1_simplex_volume#function-volume)**(const Eigen::Matrix< double, dim, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nVertices > & posM) |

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

Updated on 2026-07-29 at 15:53:54 +0000
