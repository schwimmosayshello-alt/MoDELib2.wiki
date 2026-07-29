---

![Diagram](images/structmodel_1_1_boundary_simplex_3_01dim_00_010_01_4__coll__graph.jpg)
title: model::BoundarySimplex< dim, 0 >

---

# model::BoundarySimplex< dim, 0 >



 [More...](#detailed-description)


`#include <BoundarySimplex.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[isBoundarySimplex](structmodel_1_1_boundary_simplex_3_01dim_00_010_01_4#function-isboundarysimplex)**(const [Simplex](classmodel_1_1_simplex)< dim, dim > & simplex) |
| bool | **[isRegionBoundarySimplex](structmodel_1_1_boundary_simplex_3_01dim_00_010_01_4#function-isregionboundarysimplex)**(const [Simplex](classmodel_1_1_simplex)< dim, dim > & simplex) |

## Detailed Description

```cpp
template <short int dim>
struct model::BoundarySimplex< dim, 0 >;
```

## Public Functions Documentation

### function isBoundarySimplex

```cpp
static inline bool isBoundarySimplex(
    const Simplex< dim, dim > & simplex
)
```


### function isRegionBoundarySimplex

```cpp
static inline bool isRegionBoundarySimplex(
    const Simplex< dim, dim > & simplex
)
```


-------------------------------

Updated on 2026-07-29 at 15:53:54 +0000
