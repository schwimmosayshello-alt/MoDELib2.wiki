---
title: model::SimplexBndNormal

---

# model::SimplexBndNormal






`#include <SimplexBndNormal.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](Classes/classmodel_1_1_simplex_bnd_normal.md#variable-dim), 1 > | **[VectorDim](Classes/classmodel_1_1_simplex_bnd_normal.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [VectorDim](Classes/classmodel_1_1_simplex_bnd_normal.md#typedef-vectordim) | **[get_boundaryNormal](Classes/classmodel_1_1_simplex_bnd_normal.md#function-get-boundarynormal)**(const [VectorDim](Classes/classmodel_1_1_simplex_bnd_normal.md#typedef-vectordim) & P, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_simplex_bnd_normal.md#variable-dim), [dim](Classes/classmodel_1_1_simplex_bnd_normal.md#variable-dim) > & simplex, const double & dmax) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/classmodel_1_1_simplex_bnd_normal.md#variable-dim)**  |

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::SimplexBndNormal::VectorDim;
```


## Public Functions Documentation

### function get_boundaryNormal

```cpp
static VectorDim get_boundaryNormal(
    const VectorDim & P,
    const Simplex< dim, dim > & simplex,
    const double & dmax
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =3;
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000