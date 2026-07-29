---

![Diagram](images/classmodel_1_1_sparse_null_space__coll__graph.jpg)
title: model::SparseNullSpace

---

# model::SparseNullSpace



 [More...](#detailed-description)


`#include <SparseNullSpace.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SparseNullSpace](classmodel_1_1_sparse_null_space#function-sparsenullspace)**(const SparseMatrixType & C, const Scalar & tol =Eigen::NumTraits< Scalar >::dummy_precision()) |
| const SparseMatrixType & | **[matrixZ](classmodel_1_1_sparse_null_space#function-matrixz)**() const |
| const SparseMatrixType & | **[matrixY](classmodel_1_1_sparse_null_space#function-matrixy)**() const |

## Detailed Description

```cpp
template <typename SparseMatrixType >
class model::SparseNullSpace;
```


Class template for the calculation of the null space of a sparse matrix based on the sparse QR decomposition. The input matrix [C](class_c) is decomposed as [C](class_c)=[Y Z], where Y is a full-rank matrix and Z is a ba

The solution strategy for this 

## Public Functions Documentation

### function SparseNullSpace

```cpp
inline SparseNullSpace(
    const SparseMatrixType & C,
    const Scalar & tol =Eigen::NumTraits< Scalar >::dummy_precision()
)
```


Example usage for solving the constrained minimization problem x=argmin{1/2*x^T*A*x-b*x} subject to C*x=d


### function matrixZ

```cpp
inline const SparseMatrixType & matrixZ() const
```


### function matrixY

```cpp
inline const SparseMatrixType & matrixY() const
```


-------------------------------

Updated on 2026-07-29 at 15:48:49 +0000
