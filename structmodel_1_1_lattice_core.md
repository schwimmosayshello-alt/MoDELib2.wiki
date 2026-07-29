---

![Diagram](images/structmodel_1_1_lattice_core__coll__graph.jpg)
title: model::LatticeCore

---

# model::LatticeCore



 [More...](#detailed-description)


`#include <LatticeCore.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_lattice_core#typedef-vectordimd)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](structmodel_1_1_lattice_core#typedef-matrixdimd)**  |
| typedef long long int | **[IntScalarType](structmodel_1_1_lattice_core#typedef-intscalartype)**  |
| typedef Eigen::Matrix< [IntScalarType](structmodel_1_1_lattice_core#typedef-intscalartype), dim, 1 > | **[VectorDimI](structmodel_1_1_lattice_core#typedef-vectordimi)**  |
| typedef Eigen::Matrix< [IntScalarType](structmodel_1_1_lattice_core#typedef-intscalartype), dim, dim > | **[MatrixDimI](structmodel_1_1_lattice_core#typedef-matrixdimi)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [VectorDimI](structmodel_1_1_lattice_core#typedef-vectordimi) | **[rationalApproximation](structmodel_1_1_lattice_core#function-rationalapproximation)**([VectorDimD](structmodel_1_1_lattice_core#typedef-vectordimd) v) |
| [VectorDimI](structmodel_1_1_lattice_core#typedef-vectordimi) | **[integerCoordinates](structmodel_1_1_lattice_core#function-integercoordinates)**(const [VectorDimD](structmodel_1_1_lattice_core#typedef-vectordimd) & d, const [MatrixDimD](structmodel_1_1_lattice_core#typedef-matrixdimd) & invA) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[roundTol](structmodel_1_1_lattice_core#variable-roundtol)**  |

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

Updated on 2026-07-29 at 15:38:56 +0000
