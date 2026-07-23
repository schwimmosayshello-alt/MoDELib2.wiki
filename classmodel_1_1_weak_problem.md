---
title: model::WeakProblem

---

# model::WeakProblem



 [More...](#detailed-description)


`#include <WeakProblem.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::SparseMatrix< double > | **[SparseMatrixType](Classes/classmodel_1_1_weak_problem.md#typedef-sparsematrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[WeakProblem](Classes/classmodel_1_1_weak_problem.md#function-weakproblem)**(const LHS & lhs_in, const RHS & rhs_in) |
| | **[WeakProblem](Classes/classmodel_1_1_weak_problem.md#function-weakproblem)**(LHS && lhs_in, const RHS & rhs_in) |
| | **[WeakProblem](Classes/classmodel_1_1_weak_problem.md#function-weakproblem)**(const LHS & lhs_in, RHS && rhs_in) |
| | **[WeakProblem](Classes/classmodel_1_1_weak_problem.md#function-weakproblem)**(LHS && lhs_in, RHS && rhs_in) |
| void | **[assemble](Classes/classmodel_1_1_weak_problem.md#function-assemble)**() |
| void | **[assembleWithMasterSlaveConstraints](Classes/classmodel_1_1_weak_problem.md#function-assemblewithmasterslaveconstraints)**() |
| void | **[assembleWithPenaltyConstraints](Classes/classmodel_1_1_weak_problem.md#function-assemblewithpenaltyconstraints)**(const double & pf) |
| void | **[assembleWithLagrangeConstraints](Classes/classmodel_1_1_weak_problem.md#function-assemblewithlagrangeconstraints)**() |
| Eigen::VectorXd | **[solveWithGuess](Classes/classmodel_1_1_weak_problem.md#function-solvewithguess)**(const double & tol, const TrialFunctionType & trial) |
| Eigen::VectorXd | **[solve](Classes/classmodel_1_1_weak_problem.md#function-solve)**(const double & tol) |
| Eigen::VectorXd | **[solveWithGuess](Classes/classmodel_1_1_weak_problem.md#function-solvewithguess)**(const double & tol, const Eigen::VectorXd & y) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[gSize](Classes/classmodel_1_1_weak_problem.md#variable-gsize)**  |
| [SparseMatrixType](Classes/classmodel_1_1_weak_problem.md#typedef-sparsematrixtype) | **[A](Classes/classmodel_1_1_weak_problem.md#variable-a)**  |
| Eigen::VectorXd | **[b](Classes/classmodel_1_1_weak_problem.md#variable-b)**  |
| Eigen::VectorXd | **[x](Classes/classmodel_1_1_weak_problem.md#variable-x)**  |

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

Updated on 2026-07-23 at 17:57:58 +0000