---

![Diagram](images/classmodel_1_1_schur_complement_solver__coll__graph.jpg)
title: model::SchurComplementSolver
summary: Solves the system of equations in block-form: 

---

# model::SchurComplementSolver



Solves the system of equations in block-form:  [More...](#detailed-description)


`#include <SchurComplementSolver.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SchurComplementSolver](classmodel_1_1_schur_complement_solver#function-schurcomplementsolver)**(const Eigen::MatrixXd & KQQ, const Eigen::MatrixXd & KPQ, const Eigen::VectorXd & Fq, const Eigen::VectorXd & Fp) |
| | **[SchurComplementSolver](classmodel_1_1_schur_complement_solver#function-schurcomplementsolver)**(const Eigen::MatrixXd & KQQ, const Eigen::MatrixXd & KPQ, const Eigen::VectorXd & Fq) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::LLT< Eigen::MatrixXd > | **[llt](classmodel_1_1_schur_complement_solver#variable-llt)** <br>The LLT decomposition of KQQ.  |
| const Eigen::PartialPivLU< Eigen::MatrixXd > | **[pplu](classmodel_1_1_schur_complement_solver#variable-pplu)** <br>the partial-pivot LU decomposition of KPQ*inv(KQQ)*KPQ^T  |
| Eigen::VectorXd | **[L](classmodel_1_1_schur_complement_solver#variable-l)** <br>The vector of Lagrange multipliers.  |
| Eigen::VectorXd | **[X](classmodel_1_1_schur_complement_solver#variable-x)** <br>The solution vector.  |

## Detailed Description

```cpp
class model::SchurComplementSolver;
```

Solves the system of equations in block-form: 

\[ \left[ \begin{array}{ll} K_{qq} & K_{pq}^T\\ K_{pq} & 0\\ \end{array} \right] \left[ \begin{array}{l} X_q\\ L_p \end{array} \right] = \left[ \begin{array}{l} F_q\\ F_p \end{array} \right] \] where the matrix \(K_{qq}\) is a symmetric positive definite matrix and \(K_{pq}\) is a full row-rank matrix.

The full system is symmetric but not necessarely poisitive-definite, therefore Cholesky decomposition (LLT) cannot be used. However, since \(K_{qq}\) is symmetric and positive-definite, LLT can be used for the decomposition of \(K_{qq}\). In order to take advantage of LLT and reduce the size of the overall matrix decomposition, the solution is found in the form: \[ \left\{ \begin{array}{l} L_p=\left(K_{pq}K_{qq}^{-1}K_{pq}^T\right)^{-1}\left(K_{pq}K_{qq}^{-1}F_q-F_p\right)\\ X_q=K_{qq}^{-1}\left(F_q-K_{pq}^TL_p\right) \end{array} \right. \]

Numerically this is implemented as: 

```cpp
Eigen::LLT<Eigen::MatrixXd> llt(KQQ);
Eigen::PartialPivLU<Eigen::MatrixXd> pplu(KPQ*llt.solve(KPQ.transpose()));
Eigen::VectorXd Lp = pplu.solve(KPQ*llt.solve(Fq)-Fp);
Xq  = llt.solve(Fq-KPQ.transpose()*Lp);
```

## Public Functions Documentation

### function SchurComplementSolver

```cpp
inline SchurComplementSolver(
    const Eigen::MatrixXd & KQQ,
    const Eigen::MatrixXd & KPQ,
    const Eigen::VectorXd & Fq,
    const Eigen::VectorXd & Fp
)
```


### function SchurComplementSolver

```cpp
inline SchurComplementSolver(
    const Eigen::MatrixXd & KQQ,
    const Eigen::MatrixXd & KPQ,
    const Eigen::VectorXd & Fq
)
```


## Public Attributes Documentation

### variable llt

```cpp
const Eigen::LLT< Eigen::MatrixXd > llt;
```

The LLT decomposition of KQQ. 

### variable pplu

```cpp
const Eigen::PartialPivLU< Eigen::MatrixXd > pplu;
```

the partial-pivot LU decomposition of KPQ*inv(KQQ)*KPQ^T 

### variable L

```cpp
Eigen::VectorXd L;
```

The vector of Lagrange multipliers. 

### variable X

```cpp
Eigen::VectorXd X;
```

The solution vector. 

-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
