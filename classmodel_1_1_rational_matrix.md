---
title: model::RationalMatrix

---

# model::RationalMatrix



 [More...](#detailed-description)


`#include <RationalMatrix.h>`

Inherited by [model::BiCrystal< dim >](Classes/classmodel_1_1_bi_crystal.md), [model::LatticeTransitionMatrix< dim >](Classes/structmodel_1_1_lattice_transition_matrix.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RationalMatrix](Classes/classmodel_1_1_rational_matrix.md#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](Classes/classmodel_1_1_rational_matrix.md#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](Classes/classmodel_1_1_rational_matrix.md#function-rationalmatrix)**(const MatrixDimI & Rn, const IntScalarType & Rd) |
| MatrixDimD | **[asMatrix](Classes/classmodel_1_1_rational_matrix.md#function-asmatrix)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const MatrixInt & | **[integerMatrix](Classes/classmodel_1_1_rational_matrix.md#variable-integermatrix)**  |
| const IntValueType & | **[sigma](Classes/classmodel_1_1_rational_matrix.md#variable-sigma)**  |
| const MatrixDimI & | **[integerMatrix](Classes/classmodel_1_1_rational_matrix.md#variable-integermatrix)**  |
| const IntScalarType & | **[mu](Classes/classmodel_1_1_rational_matrix.md#variable-mu)**  |

## Detailed Description

```cpp
template <int dim>
class model::RationalMatrix;
```

## Public Functions Documentation

### function RationalMatrix

```cpp
RationalMatrix(
    const MatrixDimD & R
)
```


### function RationalMatrix

```cpp
RationalMatrix(
    const MatrixDimD & R
)
```


### function RationalMatrix

```cpp
RationalMatrix(
    const MatrixDimI & Rn,
    const IntScalarType & Rd
)
```


### function asMatrix

```cpp
MatrixDimD asMatrix() const
```


## Public Attributes Documentation

### variable integerMatrix

```cpp
const MatrixInt & integerMatrix;
```


### variable sigma

```cpp
const IntValueType & sigma;
```


### variable integerMatrix

```cpp
const MatrixDimI & integerMatrix;
```


### variable mu

```cpp
const IntScalarType & mu;
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000