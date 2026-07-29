---

![Diagram](images/classmodel_1_1_simplex_bnd_normal__coll__graph.jpg)
title: model::SimplexBndNormal

---

# model::SimplexBndNormal






`#include <SimplexBndNormal.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](classmodel_1_1_simplex_bnd_normal#variable-dim), 1 > | **[VectorDim](classmodel_1_1_simplex_bnd_normal#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [VectorDim](classmodel_1_1_simplex_bnd_normal#typedef-vectordim) | **[get_boundaryNormal](classmodel_1_1_simplex_bnd_normal#function-get-boundarynormal)**(const [VectorDim](classmodel_1_1_simplex_bnd_normal#typedef-vectordim) & P, const [Simplex](classmodel_1_1_simplex)< [dim](classmodel_1_1_simplex_bnd_normal#variable-dim), [dim](classmodel_1_1_simplex_bnd_normal#variable-dim) > & simplex, const double & dmax) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](classmodel_1_1_simplex_bnd_normal#variable-dim)**  |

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

Updated on 2026-07-29 at 15:56:19 +0000
