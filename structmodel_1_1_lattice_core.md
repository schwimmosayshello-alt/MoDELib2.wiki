---
title: model::LatticeCore

---

# model::LatticeCore



 [More...](#detailed-description)


`#include <LatticeCore.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_lattice_core.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/structmodel_1_1_lattice_core.md#typedef-matrixdimd)**  |
| typedef long long int | **[IntScalarType](Classes/structmodel_1_1_lattice_core.md#typedef-intscalartype)**  |
| typedef Eigen::Matrix< [IntScalarType](Classes/structmodel_1_1_lattice_core.md#typedef-intscalartype), dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_lattice_core.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< [IntScalarType](Classes/structmodel_1_1_lattice_core.md#typedef-intscalartype), dim, dim > | **[MatrixDimI](Classes/structmodel_1_1_lattice_core.md#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [VectorDimI](Classes/structmodel_1_1_lattice_core.md#typedef-vectordimi) | **[rationalApproximation](Classes/structmodel_1_1_lattice_core.md#function-rationalapproximation)**([VectorDimD](Classes/structmodel_1_1_lattice_core.md#typedef-vectordimd) v) |
| [VectorDimI](Classes/structmodel_1_1_lattice_core.md#typedef-vectordimi) | **[integerCoordinates](Classes/structmodel_1_1_lattice_core.md#function-integercoordinates)**(const [VectorDimD](Classes/structmodel_1_1_lattice_core.md#typedef-vectordimd) & d, const [MatrixDimD](Classes/structmodel_1_1_lattice_core.md#typedef-matrixdimd) & invA) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](Classes/structmodel_1_1_lattice_core.md#variable-roundtol)**  |

## Detailed Description

```cpp
template <int dim>
struct model::LatticeCore;
```

## Public Types Documentation

### typedef VectorDimD

```cpp
typedef Eigen::Matrix< double,dim,1> model::LatticeCore< dim >::VectorDimD;
```


### typedef MatrixDimD

```cpp
typedef Eigen::Matrix<double,dim,dim> model::LatticeCore< dim >::MatrixDimD;
```


### typedef IntScalarType

```cpp
typedef long long int model::LatticeCore< dim >::IntScalarType;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<IntScalarType,dim,1> model::LatticeCore< dim >::VectorDimI;
```


### typedef MatrixDimI

```cpp
typedef Eigen::Matrix<IntScalarType,dim,dim> model::LatticeCore< dim >::MatrixDimI;
```


## Public Functions Documentation

### function rationalApproximation

```cpp
static VectorDimI rationalApproximation(
    VectorDimD v
)
```


### function integerCoordinates

```cpp
static VectorDimI integerCoordinates(
    const VectorDimD & d,
    const MatrixDimD & invA
)
```


## Public Attributes Documentation

### variable roundTol

```cpp
static constexpr double roundTol =FLT_EPSILON;
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000