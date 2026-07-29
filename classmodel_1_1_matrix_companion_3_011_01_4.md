---

![Diagram](images/classmodel_1_1_matrix_companion_3_011_01_4__coll__graph.jpg)
title: model::MatrixCompanion< 1 >

---

# model::MatrixCompanion< 1 >






`#include <MatrixCompanion.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MatrixCompanion](classmodel_1_1_matrix_companion_3_011_01_4#function-matrixcompanion)**(const VectorNcoeff & coeffsIN) |
| EigenSolverType::ComplexScalar | **[root](classmodel_1_1_matrix_companion_3_011_01_4#function-root)**(const int & i) const |
| MatrixPorder | **[getCM](classmodel_1_1_matrix_companion_3_011_01_4#function-getcm)**(const VectorNcoeff & coeffsIN) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const VectorNcoeff | **[coeffs](classmodel_1_1_matrix_companion_3_011_01_4#variable-coeffs)**  |
| const Eigen::MatrixXd | **[cM](classmodel_1_1_matrix_companion_3_011_01_4#variable-cm)**  |
| const EigenSolverType | **[es](classmodel_1_1_matrix_companion_3_011_01_4#variable-es)**  |
| const size_t | **[rootSize](classmodel_1_1_matrix_companion_3_011_01_4#variable-rootsize)**  |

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

Updated on 2026-07-29 at 15:56:19 +0000
