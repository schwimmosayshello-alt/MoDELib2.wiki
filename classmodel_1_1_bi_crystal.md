---
title: model::BiCrystal

---

# model::BiCrystal



 [More...](#detailed-description)


`#include <BiCrystal.h>`

Inherits from [model::RationalMatrix< dim >](Classes/classmodel_1_1_rational_matrix.md), [model::SmithDecomposition< dim >](Classes/classmodel_1_1_smith_decomposition.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BiCrystal](Classes/classmodel_1_1_bi_crystal.md#function-bicrystal)**(const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & A, const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & B, const bool & useRLLL =true) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & | **[A](Classes/classmodel_1_1_bi_crystal.md#variable-a)**  |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > & | **[B](Classes/classmodel_1_1_bi_crystal.md#variable-b)**  |
| const MatrixDimI | **[M](Classes/classmodel_1_1_bi_crystal.md#variable-m)**  |
| const MatrixDimI | **[N](Classes/classmodel_1_1_bi_crystal.md#variable-n)**  |
| const int | **[sigmaA](Classes/classmodel_1_1_bi_crystal.md#variable-sigmaa)**  |
| const int | **[sigmaB](Classes/classmodel_1_1_bi_crystal.md#variable-sigmab)**  |
| const int | **[sigma](Classes/classmodel_1_1_bi_crystal.md#variable-sigma)**  |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[csl](Classes/classmodel_1_1_bi_crystal.md#variable-csl)**  |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[dscl](Classes/classmodel_1_1_bi_crystal.md#variable-dscl)**  |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[Ap](Classes/classmodel_1_1_bi_crystal.md#variable-ap)**  |
| const [Lattice](Classes/classmodel_1_1_lattice.md)< dim > | **[Bp](Classes/classmodel_1_1_bi_crystal.md#variable-bp)**  |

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
| const MatrixDimI & | **[integerMatrix](Classes/classmodel_1_1_rational_matrix.md#variable-integermatrix)**  |
| const IntScalarType & | **[mu](Classes/classmodel_1_1_rational_matrix.md#variable-mu)**  |

**Public Functions inherited from [model::SmithDecomposition< dim >](Classes/classmodel_1_1_smith_decomposition.md)**

|                | Name           |
| -------------- | -------------- |
| | **[SmithDecomposition](Classes/classmodel_1_1_smith_decomposition.md#function-smithdecomposition)**(const MatrixNi & A) |
| const MatrixNi & | **[matrixU](Classes/classmodel_1_1_smith_decomposition.md#function-matrixu)**() const |
| const MatrixNi & | **[matrixD](Classes/classmodel_1_1_smith_decomposition.md#function-matrixd)**() const |
| const MatrixNi & | **[matrixV](Classes/classmodel_1_1_smith_decomposition.md#function-matrixv)**() const |
| const MatrixNi & | **[matrixX](Classes/classmodel_1_1_smith_decomposition.md#function-matrixx)**() const |
| const MatrixNi & | **[matrixY](Classes/classmodel_1_1_smith_decomposition.md#function-matrixy)**() const |


## Detailed Description

```cpp
template <int dim>
class model::BiCrystal;
```


Class template that computes the Coincident Site [Lattice](Classes/classmodel_1_1_lattice.md) ([CSL](Classes/classmodel_1_1_c_s_l.md)) of two parent lattices using the Smith decomposition method [1].

[1] Coincidence Lattices and Associated Shear Transformations 

## Public Functions Documentation

### function BiCrystal

```cpp
BiCrystal(
    const Lattice< dim > & A,
    const Lattice< dim > & B,
    const bool & useRLLL =true
)
```


## Public Attributes Documentation

### variable A

```cpp
const Lattice< dim > & A;
```


### variable B

```cpp
const Lattice< dim > & B;
```


### variable M

```cpp
const MatrixDimI M;
```


### variable N

```cpp
const MatrixDimI N;
```


### variable sigmaA

```cpp
const int sigmaA;
```


### variable sigmaB

```cpp
const int sigmaB;
```


### variable sigma

```cpp
const int sigma;
```


### variable csl

```cpp
const Lattice< dim > csl;
```


### variable dscl

```cpp
const Lattice< dim > dscl;
```


### variable Ap

```cpp
const Lattice< dim > Ap;
```


### variable Bp

```cpp
const Lattice< dim > Bp;
```


-------------------------------

Updated on 2026-07-21 at 18:38:11 +0000