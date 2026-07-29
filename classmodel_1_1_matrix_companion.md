---

![Diagram](images/classmodel_1_1_matrix_companion__coll__graph.jpg)
title: model::MatrixCompanion

---

# model::MatrixCompanion



 [More...](#detailed-description)


`#include <MatrixCompanion.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MatrixCompanion](classmodel_1_1_matrix_companion#function-matrixcompanion)**(const VectorNcoeff & coeffsIN) |
| EigenSolverType::ComplexScalar | **[root](classmodel_1_1_matrix_companion#function-root)**(const int & i) const |
| Eigen::MatrixXd | **[getCM](classmodel_1_1_matrix_companion#function-getcm)**(const VectorNcoeff & coeffsIN) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const VectorNcoeff | **[coeffs](classmodel_1_1_matrix_companion#variable-coeffs)**  |
| const Eigen::MatrixXd | **[cM](classmodel_1_1_matrix_companion#variable-cm)**  |
| const EigenSolverType | **[es](classmodel_1_1_matrix_companion#variable-es)**  |
| const size_t | **[rootSize](classmodel_1_1_matrix_companion#variable-rootsize)**  |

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

Updated on 2026-07-29 at 15:47:13 +0000
