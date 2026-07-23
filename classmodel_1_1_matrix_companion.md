---
title: model::MatrixCompanion

---

# model::MatrixCompanion



 [More...](#detailed-description)


`#include <MatrixCompanion.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MatrixCompanion](Classes/classmodel_1_1_matrix_companion.md#function-matrixcompanion)**(const VectorNcoeff & coeffsIN) |
| EigenSolverType::ComplexScalar | **[root](Classes/classmodel_1_1_matrix_companion.md#function-root)**(const int & i) const |
| Eigen::MatrixXd | **[getCM](Classes/classmodel_1_1_matrix_companion.md#function-getcm)**(const VectorNcoeff & coeffsIN) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const VectorNcoeff | **[coeffs](Classes/classmodel_1_1_matrix_companion.md#variable-coeffs)**  |
| const Eigen::MatrixXd | **[cM](Classes/classmodel_1_1_matrix_companion.md#variable-cm)**  |
| const EigenSolverType | **[es](Classes/classmodel_1_1_matrix_companion.md#variable-es)**  |
| const size_t | **[rootSize](Classes/classmodel_1_1_matrix_companion.md#variable-rootsize)**  |

## Detailed Description

```cpp
template <int pOrder>
class model::MatrixCompanion;
```

## Public Functions Documentation

### function MatrixCompanion

```cpp
inline MatrixCompanion(
    const VectorNcoeff & coeffsIN
)
```


coeffsINthe coefficients of the polynomial, from highest to lowest.


The constructor initializes the companion matrix cM, and the eigensolver es.


### function root

```cpp
inline EigenSolverType::ComplexScalar root(
    const int & i
) const
```


ian integer in 0<i<=pOrder 

the i-th root of the polynomial.


### function getCM

```cpp
static inline Eigen::MatrixXd getCM(
    const VectorNcoeff & coeffsIN
)
```


## Public Attributes Documentation

### variable coeffs

```cpp
const VectorNcoeff coeffs;
```


### variable cM

```cpp
const Eigen::MatrixXd cM;
```


### variable es

```cpp
const EigenSolverType es;
```


### variable rootSize

```cpp
const size_t rootSize;
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000