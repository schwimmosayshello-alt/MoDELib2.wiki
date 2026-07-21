---
title: model::BoundarySimplex< dim, 0 >

---

# model::BoundarySimplex< dim, 0 >



 [More...](#detailed-description)


`#include <BoundarySimplex.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[isBoundarySimplex](Classes/structmodel_1_1_boundary_simplex_3_01dim_00_010_01_4.md#function-isboundarysimplex)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > & simplex) |
| bool | **[isRegionBoundarySimplex](Classes/structmodel_1_1_boundary_simplex_3_01dim_00_010_01_4.md#function-isregionboundarysimplex)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > & simplex) |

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

Updated on 2026-07-21 at 18:47:52 +0000