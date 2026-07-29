---

![Diagram](images/classmodel_1_1_fixed_dirichlet_solver__coll__graph.jpg)
title: model::FixedDirichletSolver

---

# model::FixedDirichletSolver



 [More...](#detailed-description)


`#include <FixedDirichletSolver.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const SparseMatrixType & | **[getA](classmodel_1_1_fixed_dirichlet_solver#function-geta)**() const |
| const SparseMatrixType & | **[getT](classmodel_1_1_fixed_dirichlet_solver#function-gett)**() const |
| | **[FixedDirichletSolver](classmodel_1_1_fixed_dirichlet_solver#function-fixeddirichletsolver)**(const bool & use_directSolver_in, const double & tol) |
| Eigen::VectorXd | **[solve](classmodel_1_1_fixed_dirichlet_solver#function-solve)**(const Eigen::VectorXd & b) const |
| template <typename BilinearWeakFormType \> <br>void | **[compute](classmodel_1_1_fixed_dirichlet_solver#function-compute)**(const BilinearWeakFormType & bWF) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const bool | **[use_directSolver](classmodel_1_1_fixed_dirichlet_solver#variable-use-directsolver)**  |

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

Updated on 2026-07-29 at 15:47:12 +0000
