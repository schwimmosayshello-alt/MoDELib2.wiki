---
title: model::BoundarySimplex< dim, 1 >

---

# model::BoundarySimplex< dim, 1 >



 [More...](#detailed-description)


`#include <BoundarySimplex.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[isBoundarySimplex](Classes/structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4.md#function-isboundarysimplex)**(const [SimplexChild](Classes/classmodel_1_1_simplex_child.md)< dim, dim-1 > & simplexChild) |
| bool | **[isRegionBoundarySimplex](Classes/structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4.md#function-isregionboundarysimplex)**(const [SimplexChild](Classes/classmodel_1_1_simplex_child.md)< dim, dim-1 > & simplexChild) |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](Classes/structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4.md#function-outnormal)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim-1 > & simplexChild) |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](Classes/structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4.md#function-outnormal)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim-1 > & simplexChild, const size_t & rID) |

## Detailed Description

```cpp
template <short int dim>
struct model::BoundarySimplex< dim, 1 >;
```

## Public Functions Documentation

### function isBoundarySimplex

```cpp
static inline bool isBoundarySimplex(
    const SimplexChild< dim, dim-1 > & simplexChild
)
```


### function isRegionBoundarySimplex

```cpp
static inline bool isRegionBoundarySimplex(
    const SimplexChild< dim, dim-1 > & simplexChild
)
```


### function outNormal

```cpp
static inline Eigen::Matrix< double, dim, 1 > outNormal(
    const Simplex< dim, dim-1 > & simplexChild
)
```


### function outNormal

```cpp
static inline Eigen::Matrix< double, dim, 1 > outNormal(
    const Simplex< dim, dim-1 > & simplexChild,
    const size_t & rID
)
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000