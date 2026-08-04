---

![Diagram](images/structmodel_1_1_lattice_transition_matrix__inherit__graph.jpg)
title: model::LatticeTransitionMatrix

---

# model::LatticeTransitionMatrix



 [More...](#detailed-description)


`#include <LatticeTransitionMatrix.h>`

Inherits from [model::RationalMatrix< dim >](classmodel_1_1_rational_matrix)

Inherited by [model::CSL< dim >](classmodel_1_1_c_s_l), [model::DSCL< dim >](classmodel_1_1_d_s_c_l)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_lattice_transition_matrix#typedef-vectordimd)**  |
| typedef Eigen::Matrix< long int, dim, 1 > | **[VectorDimI](structmodel_1_1_lattice_transition_matrix#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](structmodel_1_1_lattice_transition_matrix#typedef-matrixdimd)**  |
| typedef [Lattice](classmodel_1_1_lattice)< dim > | **[LatticeType](structmodel_1_1_lattice_transition_matrix#typedef-latticetype)**  |
| typedef long long int | **[IntValueType](structmodel_1_1_lattice_transition_matrix#typedef-intvaluetype)**  |
| typedef Eigen::Matrix< [IntValueType](structmodel_1_1_lattice_transition_matrix#typedef-intvaluetype), dim, dim > | **[MatrixInt](structmodel_1_1_lattice_transition_matrix#typedef-matrixint)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [IntValueType](structmodel_1_1_lattice_transition_matrix#typedef-intvaluetype) | **[gcd](structmodel_1_1_lattice_transition_matrix#function-gcd)**(const [IntValueType](structmodel_1_1_lattice_transition_matrix#typedef-intvaluetype) & a, const [IntValueType](structmodel_1_1_lattice_transition_matrix#typedef-intvaluetype) & b) |
| [RationalMatrix](classmodel_1_1_rational_matrix)< dim > | **[getTransitionMatrix](structmodel_1_1_lattice_transition_matrix#function-gettransitionmatrix)**(const [LatticeType](structmodel_1_1_lattice_transition_matrix#typedef-latticetype) & A, const [LatticeType](structmodel_1_1_lattice_transition_matrix#typedef-latticetype) & B) |
| | **[LatticeTransitionMatrix](structmodel_1_1_lattice_transition_matrix#function-latticetransitionmatrix)**(const [LatticeType](structmodel_1_1_lattice_transition_matrix#typedef-latticetype) & A_in, const [LatticeType](structmodel_1_1_lattice_transition_matrix#typedef-latticetype) & B_in) |

## Additional inherited members

**Public Functions inherited from [model::RationalMatrix< dim >](classmodel_1_1_rational_matrix)**

|                | Name           |
| -------------- | -------------- |
| | **[RationalMatrix](classmodel_1_1_rational_matrix#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](classmodel_1_1_rational_matrix#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](classmodel_1_1_rational_matrix#function-rationalmatrix)**(const MatrixDimI & Rn, const IntScalarType & Rd) |
| MatrixDimD | **[asMatrix](classmodel_1_1_rational_matrix#function-asmatrix)**() const |

**Public Attributes inherited from [model::RationalMatrix< dim >](classmodel_1_1_rational_matrix)**

|                | Name           |
| -------------- | -------------- |
| const MatrixInt & | **[integerMatrix](classmodel_1_1_rational_matrix#variable-integermatrix)**  |
| const IntValueType & | **[sigma](classmodel_1_1_rational_matrix#variable-sigma)**  |
| const MatrixDimI & | **[integerMatrix](classmodel_1_1_rational_matrix#variable-integermatrix)**  |
| const IntScalarType & | **[mu](classmodel_1_1_rational_matrix#variable-mu)**  |


## Detailed Description

```cpp
template <int dim>
struct model::LatticeTransitionMatrix;
```


Class template that computes the Coincident Site [Lattice](classmodel_1_1_lattice) ([CSL](classmodel_1_1_c_s_l)) of two parent lattices using the Smith decomposition method [1].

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


Class template that computes the Coincident Site [Lattice](classmodel_1_1_lattice) ([CSL](classmodel_1_1_c_s_l)) of two parent lattices using the Smith decomposition method [1].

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

Updated on 2026-08-04 at 19:38:12 +0000
