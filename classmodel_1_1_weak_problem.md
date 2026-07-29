---

![Diagram](images/classmodel_1_1_weak_problem__coll__graph.jpg)
title: model::WeakProblem

---

# model::WeakProblem



 [More...](#detailed-description)


`#include <WeakProblem.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::SparseMatrix< double > | **[SparseMatrixType](classmodel_1_1_weak_problem#typedef-sparsematrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[WeakProblem](classmodel_1_1_weak_problem#function-weakproblem)**(const LHS & lhs_in, const RHS & rhs_in) |
| | **[WeakProblem](classmodel_1_1_weak_problem#function-weakproblem)**(LHS && lhs_in, const RHS & rhs_in) |
| | **[WeakProblem](classmodel_1_1_weak_problem#function-weakproblem)**(const LHS & lhs_in, RHS && rhs_in) |
| | **[WeakProblem](classmodel_1_1_weak_problem#function-weakproblem)**(LHS && lhs_in, RHS && rhs_in) |
| void | **[assemble](classmodel_1_1_weak_problem#function-assemble)**() |
| void | **[assembleWithMasterSlaveConstraints](classmodel_1_1_weak_problem#function-assemblewithmasterslaveconstraints)**() |
| void | **[assembleWithPenaltyConstraints](classmodel_1_1_weak_problem#function-assemblewithpenaltyconstraints)**(const double & pf) |
| void | **[assembleWithLagrangeConstraints](classmodel_1_1_weak_problem#function-assemblewithlagrangeconstraints)**() |
| Eigen::VectorXd | **[solveWithGuess](classmodel_1_1_weak_problem#function-solvewithguess)**(const double & tol, const TrialFunctionType & trial) |
| Eigen::VectorXd | **[solve](classmodel_1_1_weak_problem#function-solve)**(const double & tol) |
| Eigen::VectorXd | **[solveWithGuess](classmodel_1_1_weak_problem#function-solvewithguess)**(const double & tol, const Eigen::VectorXd & y) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[gSize](classmodel_1_1_weak_problem#variable-gsize)**  |
| [SparseMatrixType](classmodel_1_1_weak_problem#typedef-sparsematrixtype) | **[A](classmodel_1_1_weak_problem#variable-a)**  |
| Eigen::VectorXd | **[b](classmodel_1_1_weak_problem#variable-b)**  |
| Eigen::VectorXd | **[x](classmodel_1_1_weak_problem#variable-x)**  |

## Detailed Description

```cpp
template <typename LHS ,
typename RHS >
class model::WeakProblem;
```

## Public Types Documentation

### typedef SparseMatrixType

```cpp
typedef Eigen::SparseMatrix<double> model::WeakProblem< LHS, RHS >::SparseMatrixType;
```


## Public Functions Documentation

### function WeakProblem

```cpp
inline WeakProblem(
    const LHS & lhs_in,
    const RHS & rhs_in
)
```


### function WeakProblem

```cpp
inline WeakProblem(
    LHS && lhs_in,
    const RHS & rhs_in
)
```


### function WeakProblem

```cpp
inline WeakProblem(
    const LHS & lhs_in,
    RHS && rhs_in
)
```


### function WeakProblem

```cpp
inline WeakProblem(
    LHS && lhs_in,
    RHS && rhs_in
)
```


### function assemble

```cpp
inline void assemble()
```


### function assembleWithMasterSlaveConstraints

```cpp
inline void assembleWithMasterSlaveConstraints()
```


### function assembleWithPenaltyConstraints

```cpp
inline void assembleWithPenaltyConstraints(
    const double & pf
)
```


pfthe penalty multiplicative factor


### function assembleWithLagrangeConstraints

```cpp
inline void assembleWithLagrangeConstraints()
```


### function solveWithGuess

```cpp
inline Eigen::VectorXd solveWithGuess(
    const double & tol,
    const TrialFunctionType & trial
)
```


### function solve

```cpp
inline Eigen::VectorXd solve(
    const double & tol
)
```


### function solveWithGuess

```cpp
inline Eigen::VectorXd solveWithGuess(
    const double & tol,
    const Eigen::VectorXd & y
)
```


## Public Attributes Documentation

### variable gSize

```cpp
const size_t gSize;
```


### variable A

```cpp
SparseMatrixType A;
```


### variable b

```cpp
Eigen::VectorXd b;
```


### variable x

```cpp
Eigen::VectorXd x;
```


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
