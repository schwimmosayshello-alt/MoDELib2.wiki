---
title: model::BoundarySimplex

---

# model::BoundarySimplex



 [More...](#detailed-description)


`#include <BoundarySimplex.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[isBoundarySimplex](Classes/structmodel_1_1_boundary_simplex.md#function-isboundarysimplex)**(const [SimplexChild](Classes/classmodel_1_1_simplex_child.md)< dim, dim-dmo > & simplexChild) |
| bool | **[isRegionBoundarySimplex](Classes/structmodel_1_1_boundary_simplex.md#function-isregionboundarysimplex)**(const [SimplexChild](Classes/classmodel_1_1_simplex_child.md)< dim, dim-dmo > & simplexChild) |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](Classes/structmodel_1_1_boundary_simplex.md#function-outnormal)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim-dmo > & simplexChild) |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](Classes/structmodel_1_1_boundary_simplex.md#function-outnormal)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim-dmo > & simplexChild, const size_t & rID) |

## Detailed Description

```cpp
template <short int dim,
short int dmo>
struct model::BoundarySimplex;
```

## Public Functions Documentation

### function isBoundarySimplex

```cpp
static inline bool isBoundarySimplex(
    const SimplexChild< dim, dim-dmo > & simplexChild
)
```


### function isRegionBoundarySimplex

```cpp
static inline bool isRegionBoundarySimplex(
    const SimplexChild< dim, dim-dmo > & simplexChild
)
```


### function outNormal

```cpp
static inline Eigen::Matrix< double, dim, 1 > outNormal(
    const Simplex< dim, dim-dmo > & simplexChild
)
```


### function outNormal

```cpp
static inline Eigen::Matrix< double, dim, 1 > outNormal(
    const Simplex< dim, dim-dmo > & simplexChild,
    const size_t & rID
)
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000