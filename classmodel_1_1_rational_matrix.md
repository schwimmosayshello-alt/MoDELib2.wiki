---

![Diagram](images/classmodel_1_1_rational_matrix__inherit__graph.jpg)
title: model::RationalMatrix

---

# model::RationalMatrix



 [More...](#detailed-description)


`#include <RationalMatrix.h>`

Inherited by [model::BiCrystal< dim >](classmodel_1_1_bi_crystal), [model::LatticeTransitionMatrix< dim >](structmodel_1_1_lattice_transition_matrix)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RationalMatrix](classmodel_1_1_rational_matrix#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](classmodel_1_1_rational_matrix#function-rationalmatrix)**(const MatrixDimD & R) |
| | **[RationalMatrix](classmodel_1_1_rational_matrix#function-rationalmatrix)**(const MatrixDimI & Rn, const IntScalarType & Rd) |
| MatrixDimD | **[asMatrix](classmodel_1_1_rational_matrix#function-asmatrix)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const MatrixInt & | **[integerMatrix](classmodel_1_1_rational_matrix#variable-integermatrix)**  |
| const IntValueType & | **[sigma](classmodel_1_1_rational_matrix#variable-sigma)**  |
| const MatrixDimI & | **[integerMatrix](classmodel_1_1_rational_matrix#variable-integermatrix)**  |
| const IntScalarType & | **[mu](classmodel_1_1_rational_matrix#variable-mu)**  |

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

Updated on 2026-10-02 at 16:59:02 +0000
