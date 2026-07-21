---
title: model::FixedDirichletSolver

---

# model::FixedDirichletSolver



 [More...](#detailed-description)


`#include <FixedDirichletSolver.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const SparseMatrixType & | **[getA](Classes/classmodel_1_1_fixed_dirichlet_solver.md#function-geta)**() const |
| const SparseMatrixType & | **[getT](Classes/classmodel_1_1_fixed_dirichlet_solver.md#function-gett)**() const |
| | **[FixedDirichletSolver](Classes/classmodel_1_1_fixed_dirichlet_solver.md#function-fixeddirichletsolver)**(const bool & use_directSolver_in, const double & tol) |
| Eigen::VectorXd | **[solve](Classes/classmodel_1_1_fixed_dirichlet_solver.md#function-solve)**(const Eigen::VectorXd & b) const |
| template <typename BilinearWeakFormType \> <br>void | **[compute](Classes/classmodel_1_1_fixed_dirichlet_solver.md#function-compute)**(const BilinearWeakFormType & bWF) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const bool | **[use_directSolver](Classes/classmodel_1_1_fixed_dirichlet_solver.md#variable-use-directsolver)**  |

## Detailed Description

```cpp
template <typename DirectSolverType ,
typename IterativeSolverType >
class model::FixedDirichletSolver;
```

## Public Functions Documentation

### function getA

```cpp
inline const SparseMatrixType & getA() const
```


### function getT

```cpp
inline const SparseMatrixType & getT() const
```


### function FixedDirichletSolver

```cpp
inline FixedDirichletSolver(
    const bool & use_directSolver_in,
    const double & tol
)
```


### function solve

```cpp
inline Eigen::VectorXd solve(
    const Eigen::VectorXd & b
) const
```


bthe rhs of A*x=b 

ythe guess for x


### function compute

```cpp
template <typename BilinearWeakFormType >
inline void compute(
    const BilinearWeakFormType & bWF
)
```


## Public Attributes Documentation

### variable use_directSolver

```cpp
const bool use_directSolver;
```


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000