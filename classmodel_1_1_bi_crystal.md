---

![Diagram](images/classmodel_1_1_bi_crystal__inherit__graph.jpg)
title: model::BiCrystal

---

# model::BiCrystal



 [More...](#detailed-description)


`#include <BiCrystal.h>`

Inherits from [model::RationalMatrix< dim >](classmodel_1_1_rational_matrix), [model::SmithDecomposition< dim >](classmodel_1_1_smith_decomposition)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BiCrystal](classmodel_1_1_bi_crystal#function-bicrystal)**(const [Lattice](classmodel_1_1_lattice)< dim > & A, const [Lattice](classmodel_1_1_lattice)< dim > & B, const bool & useRLLL =true) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Lattice](classmodel_1_1_lattice)< dim > & | **[A](classmodel_1_1_bi_crystal#variable-a)**  |
| const [Lattice](classmodel_1_1_lattice)< dim > & | **[B](classmodel_1_1_bi_crystal#variable-b)**  |
| const MatrixDimI | **[M](classmodel_1_1_bi_crystal#variable-m)**  |
| const MatrixDimI | **[N](classmodel_1_1_bi_crystal#variable-n)**  |
| const int | **[sigmaA](classmodel_1_1_bi_crystal#variable-sigmaa)**  |
| const int | **[sigmaB](classmodel_1_1_bi_crystal#variable-sigmab)**  |
| const int | **[sigma](classmodel_1_1_bi_crystal#variable-sigma)**  |
| const [Lattice](classmodel_1_1_lattice)< dim > | **[csl](classmodel_1_1_bi_crystal#variable-csl)**  |
| const [Lattice](classmodel_1_1_lattice)< dim > | **[dscl](classmodel_1_1_bi_crystal#variable-dscl)**  |
| const [Lattice](classmodel_1_1_lattice)< dim > | **[Ap](classmodel_1_1_bi_crystal#variable-ap)**  |
| const [Lattice](classmodel_1_1_lattice)< dim > | **[Bp](classmodel_1_1_bi_crystal#variable-bp)**  |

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
| const MatrixDimI & | **[integerMatrix](classmodel_1_1_rational_matrix#variable-integermatrix)**  |
| const IntScalarType & | **[mu](classmodel_1_1_rational_matrix#variable-mu)**  |

**Public Functions inherited from [model::SmithDecomposition< dim >](classmodel_1_1_smith_decomposition)**

|                | Name           |
| -------------- | -------------- |
| | **[SmithDecomposition](classmodel_1_1_smith_decomposition#function-smithdecomposition)**(const MatrixNi & A) |
| const MatrixNi & | **[matrixU](classmodel_1_1_smith_decomposition#function-matrixu)**() const |
| const MatrixNi & | **[matrixD](classmodel_1_1_smith_decomposition#function-matrixd)**() const |
| const MatrixNi & | **[matrixV](classmodel_1_1_smith_decomposition#function-matrixv)**() const |
| const MatrixNi & | **[matrixX](classmodel_1_1_smith_decomposition#function-matrixx)**() const |
| const MatrixNi & | **[matrixY](classmodel_1_1_smith_decomposition#function-matrixy)**() const |


## Detailed Description

```cpp
template <int dim>
class model::BiCrystal;
```


Class template that computes the Coincident Site [Lattice](classmodel_1_1_lattice) ([CSL](classmodel_1_1_c_s_l)) of two parent lattices using the Smith decomposition method [1].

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

Updated on 2026-08-12 at 15:55:21 +0000
