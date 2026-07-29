---

![Diagram](images/classmodel_1_1_null_space_solver__coll__graph.jpg)
title: model::NullSpaceSolver

---

# model::NullSpaceSolver



 [More...](#detailed-description)


`#include <NullSpaceSolver.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NullSpaceSolver](classmodel_1_1_null_space_solver#function-nullspacesolver)**(const SparseMatrixType & K, const SparseMatrixType & C) |
| Eigen::VectorXd | **[solve](classmodel_1_1_null_space_solver#function-solve)**(const Eigen::VectorXd & f, const Eigen::VectorXd & g) |
| Eigen::VectorXd | **[solve](classmodel_1_1_null_space_solver#function-solve)**(const Eigen::VectorXd & f) |
| const Eigen::VectorXd & | **[y](classmodel_1_1_null_space_solver#function-y)**() const |
| const Eigen::VectorXd & | **[z](classmodel_1_1_null_space_solver#function-z)**() const |
| const SparseMatrixType & | **[matrixZ](classmodel_1_1_null_space_solver#function-matrixz)**() const |
| const SparseMatrixType & | **[matrixY](classmodel_1_1_null_space_solver#function-matrixy)**() const |

## Detailed Description

```cpp
template <typename SparseMatrixType >
class model::NullSpaceSolver;
```

## Public Functions Documentation

### function NullSpaceSolver

```cpp
inline NullSpaceSolver(
    const SparseMatrixType & K,
    const SparseMatrixType & C
)
```


### function solve

```cpp
inline Eigen::VectorXd solve(
    const Eigen::VectorXd & f,
    const Eigen::VectorXd & g
)
```


Solves for the current constraint matrix


### function solve

```cpp
inline Eigen::VectorXd solve(
    const Eigen::VectorXd & f
)
```


Solves for the current constraint matrix


### function y

```cpp
inline const Eigen::VectorXd & y() const
```


the vector y which is used to compute to solution as x=Y*y+Z*z


### function z

```cpp
inline const Eigen::VectorXd & z() const
```


the vector z which is used to compute to solution as x=Y*y+Z*z


### function matrixZ

```cpp
inline const SparseMatrixType & matrixZ() const
```


the matrix Z which is used to compute to solution as x=Y*y+Z*z The matrix Z is the null-space of the constaint matrix [C](class_c)


### function matrixY

```cpp
inline const SparseMatrixType & matrixY() const
```


the matrix Y which is used to compute to solution as x=Y*y+Z*z


-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
