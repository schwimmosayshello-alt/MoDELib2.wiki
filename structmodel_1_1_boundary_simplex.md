---

![Diagram](images/structmodel_1_1_boundary_simplex__coll__graph.jpg)
title: model::BoundarySimplex

---

# model::BoundarySimplex



 [More...](#detailed-description)


`#include <BoundarySimplex.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[isBoundarySimplex](structmodel_1_1_boundary_simplex#function-isboundarysimplex)**(const [SimplexChild](classmodel_1_1_simplex_child)< dim, dim-dmo > & simplexChild) |
| bool | **[isRegionBoundarySimplex](structmodel_1_1_boundary_simplex#function-isregionboundarysimplex)**(const [SimplexChild](classmodel_1_1_simplex_child)< dim, dim-dmo > & simplexChild) |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](structmodel_1_1_boundary_simplex#function-outnormal)**(const [Simplex](classmodel_1_1_simplex)< dim, dim-dmo > & simplexChild) |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](structmodel_1_1_boundary_simplex#function-outnormal)**(const [Simplex](classmodel_1_1_simplex)< dim, dim-dmo > & simplexChild, const size_t & rID) |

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

Updated on 2026-07-29 at 15:53:54 +0000
