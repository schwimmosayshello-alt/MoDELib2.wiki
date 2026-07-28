---
title: model::LatticeTransitionMatrix

---

# model::LatticeTransitionMatrix



 [More...](#detailed-description)


`#include <LatticeTransitionMatrix.h>`

Inherits from [model::RationalMatrix< dim >](Classes/classmodel_1_1_rational_matrix.md)

Inherited by [model::CSL< dim >](Classes/classmodel_1_1_c_s_l.md), [model::DSCL< dim >](Classes/classmodel_1_1_d_s_c_l.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-matrixdimd)**  |
| typedef [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[LatticeType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-latticetype)**  |
| typedef long long int | **[IntValueType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-intvaluetype)**  |
| typedef Eigen::Matrix< [IntValueType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-intvaluetype), dim, dim > | **[MatrixInt](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-matrixint)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [IntValueType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-intvaluetype) | **[gcd](Classes/structmodel_1_1_lattice_transition_matrix.md#function-gcd)**(const [IntValueType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-intvaluetype) & a, const [IntValueType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-intvaluetype) & b) |
| [RationalMatrix](Classes/classmodel_1_1_rational_matrix.md)< dim > | **[getTransitionMatrix](Classes/structmodel_1_1_lattice_transition_matrix.md#function-gettransitionmatrix)**(const [LatticeType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-latticetype) & A, const [LatticeType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-latticetype) & B) |
| | **[LatticeTransitionMatrix](Classes/structmodel_1_1_lattice_transition_matrix.md#function-latticetransitionmatrix)**(const [LatticeType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-latticetype) & A_in, const [LatticeType](Classes/structmodel_1_1_lattice_transition_matrix.md#typedef-latticetype) & B_in) |

## Additional inherited members

**Public Functions inherited from [model::RationalMatrix< dim >](Classes/classmodel_1_1_rational_matrix.md)**

|                | Name           |
| -------------- | -------------- |
| | **[RationalMatrix](Classes/classmodel_1_1_rational_matrix.md#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](Classes/classmodel_1_1_rational_matrix.md#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](Classes/classmodel_1_1_rational_matrix.md#function-rationalmatrix)**(const MatrixDimI & Rn, const IntScalarType & Rd) |
| MatrixDimD | **[asMatrix](Classes/classmodel_1_1_rational_matrix.md#function-asmatrix)**() const |

**Public Attributes inherited from [model::RationalMatrix< dim >](Classes/classmodel_1_1_rational_matrix.md)**

|                | Name           |
| -------------- | -------------- |
| const MatrixInt & | **[integerMatrix](Classes/classmodel_1_1_rational_matrix.md#variable-integermatrix)**  |
| const IntValueType & | **[sigma](Classes/classmodel_1_1_rational_matrix.md#variable-sigma)**  |
| const MatrixDimI & | **[integerMatrix](Classes/classmodel_1_1_rational_matrix.md#variable-integermatrix)**  |
| const IntScalarType & | **[mu](Classes/classmodel_1_1_rational_matrix.md#variable-mu)**  |


## Detailed Description

```cpp
template <int dim>
struct model::LatticeTransitionMatrix;
```


Class template that computes the Coincident Site [Lattice](Classes/classmodel_1_1_lattice.md) ([CSL](Classes/classmodel_1_1_c_s_l.md)) of two parent lattices using the Smith decomposition method [1].

[1] Coincidence Lattices and Associated Shear Transformations 

## Public Types Documentation

### typedef VectorDimD

```cpp
typedef Eigen::Matrix< double,dim,1> model::LatticeTransitionMatrix< dim >::VectorDimD;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<long int,dim,1> model::LatticeTransitionMatrix< dim >::VectorDimI;
```


### typedef MatrixDimD

```cpp
typedef Eigen::Matrix<double,dim,dim> model::LatticeTransitionMatrix< dim >::MatrixDimD;
```


### typedef LatticeType

```cpp
typedef Lattice<dim> model::LatticeTransitionMatrix< dim >::LatticeType;
```


### typedef IntValueType

```cpp
typedef long long int model::LatticeTransitionMatrix< dim >::IntValueType;
```


### typedef MatrixInt

```cpp
typedef Eigen::Matrix<IntValueType,dim,dim> model::LatticeTransitionMatrix< dim >::MatrixInt;
```


## Public Functions Documentation

### function gcd

```cpp
static IntValueType gcd(
    const IntValueType & a,
    const IntValueType & b
)
```


Class template that computes the Coincident Site [Lattice](Classes/classmodel_1_1_lattice.md) ([CSL](Classes/classmodel_1_1_c_s_l.md)) of two parent lattices using the Smith decomposition method [1].

[1] Coincidence Lattices and Associated Shear Transformations 


### function getTransitionMatrix

```cpp
static RationalMatrix< dim > getTransitionMatrix(
    const LatticeType & A,
    const LatticeType & B
)
```


### function LatticeTransitionMatrix

```cpp
LatticeTransitionMatrix(
    const LatticeType & A_in,
    const LatticeType & B_in
)
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000