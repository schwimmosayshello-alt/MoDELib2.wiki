---

![Diagram](images/structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4__coll__graph.jpg)
title: model::BoundarySimplex< dim, 1 >

---

# model::BoundarySimplex< dim, 1 >



 [More...](#detailed-description)


`#include <BoundarySimplex.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[isBoundarySimplex](structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4#function-isboundarysimplex)**(const [SimplexChild](classmodel_1_1_simplex_child)< dim, dim-1 > & simplexChild) |
| bool | **[isRegionBoundarySimplex](structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4#function-isregionboundarysimplex)**(const [SimplexChild](classmodel_1_1_simplex_child)< dim, dim-1 > & simplexChild) |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4#function-outnormal)**(const [Simplex](classmodel_1_1_simplex)< dim, dim-1 > & simplexChild) |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](structmodel_1_1_boundary_simplex_3_01dim_00_011_01_4#function-outnormal)**(const [Simplex](classmodel_1_1_simplex)< dim, dim-1 > & simplexChild, const size_t & rID) |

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

Updated on 2026-07-29 at 15:47:13 +0000
