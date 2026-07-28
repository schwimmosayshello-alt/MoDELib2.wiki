---
title: model::PlanesIntersection

---

# model::PlanesIntersection



 [More...](#detailed-description)


`#include <PlanesIntersection.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, Eigen::Dynamic, Eigen::Dynamic > | **[MatrixDimDynamic](Classes/structmodel_1_1_planes_intersection.md#typedef-matrixdimdynamic)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_planes_intersection.md#typedef-vectordim)**  |
| typedef Eigen::JacobiSVD< [MatrixDimDynamic](Classes/structmodel_1_1_planes_intersection.md#typedef-matrixdimdynamic) > | **[SVDsolverType](Classes/structmodel_1_1_planes_intersection.md#typedef-svdsolvertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PlanesIntersection](Classes/structmodel_1_1_planes_intersection.md#function-planesintersection)**(const [MatrixDimDynamic](Classes/structmodel_1_1_planes_intersection.md#typedef-matrixdimdynamic) & N, const [MatrixDimDynamic](Classes/structmodel_1_1_planes_intersection.md#typedef-matrixdimdynamic) & P, const double & tol =FLT_EPSILON) |
| std::pair< bool, [VectorDim](Classes/structmodel_1_1_planes_intersection.md#typedef-vectordim) > | **[snap](Classes/structmodel_1_1_planes_intersection.md#function-snap)**(const [VectorDim](Classes/structmodel_1_1_planes_intersection.md#typedef-vectordim) & x) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::pair< [MatrixDimDynamic](Classes/structmodel_1_1_planes_intersection.md#typedef-matrixdimdynamic), [MatrixDimDynamic](Classes/structmodel_1_1_planes_intersection.md#typedef-matrixdimdynamic) > | **[NP](Classes/structmodel_1_1_planes_intersection.md#variable-np)**  |
| const [SVDsolverType](Classes/structmodel_1_1_planes_intersection.md#typedef-svdsolvertype) | **[svd](Classes/structmodel_1_1_planes_intersection.md#variable-svd)**  |

## Detailed Description

```cpp
template <int dim>
struct model::PlanesIntersection;
```

## Public Types Documentation

### typedef MatrixDimDynamic

```cpp
typedef Eigen::Matrix<double,Eigen::Dynamic,Eigen::Dynamic> model::PlanesIntersection< dim >::MatrixDimDynamic;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PlanesIntersection< dim >::VectorDim;
```


### typedef SVDsolverType

```cpp
typedef Eigen::JacobiSVD<MatrixDimDynamic> model::PlanesIntersection< dim >::SVDsolverType;
```


## Public Functions Documentation

### function PlanesIntersection

```cpp
PlanesIntersection(
    const MatrixDimDynamic & N,
    const MatrixDimDynamic & P,
    const double & tol =FLT_EPSILON
)
```


### function snap

```cpp
std::pair< bool, VectorDim > snap(
    const VectorDim & x
) const
```


xpoint to be snapped to the intersection between the planes 

a pair where pair.first is true if snapping was successful, and pair.second is the position of the snapped point


The snapped point y minimizes the distance from x constrained to y belonging to the planes. Using lgrange multipliers, the solution is y=x-N*lam, where lam is a vector of Lagrance multipliers solving N^T*N _lam = b, and b_k = n_k_(x-P_k), where n_k and P_k are the normal and origin of the k0th plane. We solve this using svd, hence we get the "best solution", which may not actually satisfy the contraints if the planes are not intersecting. Hence we check that the solution actually belongs to the intersectoin between the planes before returning it.


## Public Attributes Documentation

### variable NP

```cpp
const std::pair< MatrixDimDynamic, MatrixDimDynamic > NP;
```


### variable svd

```cpp
const SVDsolverType svd;
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000