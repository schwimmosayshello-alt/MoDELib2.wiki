---
title: model::MatrixCompanion< 1 >

---

# model::MatrixCompanion< 1 >






`#include <MatrixCompanion.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MatrixCompanion](Classes/classmodel_1_1_matrix_companion_3_011_01_4.md#function-matrixcompanion)**(const VectorNcoeff & coeffsIN) |
| EigenSolverType::ComplexScalar | **[root](Classes/classmodel_1_1_matrix_companion_3_011_01_4.md#function-root)**(const int & i) const |
| MatrixPorder | **[getCM](Classes/classmodel_1_1_matrix_companion_3_011_01_4.md#function-getcm)**(const VectorNcoeff & coeffsIN) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const VectorNcoeff | **[coeffs](Classes/classmodel_1_1_matrix_companion_3_011_01_4.md#variable-coeffs)**  |
| const Eigen::MatrixXd | **[cM](Classes/classmodel_1_1_matrix_companion_3_011_01_4.md#variable-cm)**  |
| const EigenSolverType | **[es](Classes/classmodel_1_1_matrix_companion_3_011_01_4.md#variable-es)**  |
| const size_t | **[rootSize](Classes/classmodel_1_1_matrix_companion_3_011_01_4.md#variable-rootsize)**  |

## Public Functions Documentation

### function MatrixCompanion

```cpp
inline MatrixCompanion(
    const VectorNcoeff & coeffsIN
)
```


### function root

```cpp
inline EigenSolverType::ComplexScalar root(
    const int & i
) const
```


### function getCM

```cpp
static inline MatrixPorder getCM(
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

Updated on 2026-07-21 at 19:11:21 +0000