---
title: model::SmithDecomposition

---

# model::SmithDecomposition



 [More...](#detailed-description)


`#include <SmithDecomposition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SmithDecomposition](Classes/classmodel_1_1_smith_decomposition.md#function-smithdecomposition)**(const MatrixNi & A) |
| const MatrixNi & | **[matrixU](Classes/classmodel_1_1_smith_decomposition.md#function-matrixu)**() const |
| const MatrixNi & | **[matrixD](Classes/classmodel_1_1_smith_decomposition.md#function-matrixd)**() const |
| const MatrixNi & | **[matrixV](Classes/classmodel_1_1_smith_decomposition.md#function-matrixv)**() const |
| const MatrixNi & | **[matrixX](Classes/classmodel_1_1_smith_decomposition.md#function-matrixx)**() const |
| const MatrixNi & | **[matrixY](Classes/classmodel_1_1_smith_decomposition.md#function-matrixy)**() const |

## Detailed Description

```cpp
template <int N>
class model::SmithDecomposition;
```


Class template which computes the Smith normal (or canonical) form of a square matrix of integers [A](Classes/class_a.md).

The decomposition is: [A](Classes/class_a.md)=X*D*Y where X and Y are unimodular integers matrices [D](Classes/class_d.md) is a diagonal ingeter matrix such that [D(k,k)](Classes/class_d.md) divides [D](Classes/class_d.md)(k+1,k+1) The class also computes the matrices U and V such that [D](Classes/class_d.md)=U*A*V where U=inv(X) and V=inv(Y) are also unimodular integer matrices. 

## Public Functions Documentation

### function SmithDecomposition

```cpp
inline SmithDecomposition(
    const MatrixNi & A
)
```


The algorithm follows section 2 in GEORGE HAVAS AND BOHDAN S. MAJEWSKI, Integer Matrix Diagonalization, J. Symbolic Computation (1997) 24, 399–408.


### function matrixU

```cpp
inline const MatrixNi & matrixU() const
```


### function matrixD

```cpp
inline const MatrixNi & matrixD() const
```


### function matrixV

```cpp
inline const MatrixNi & matrixV() const
```


### function matrixX

```cpp
inline const MatrixNi & matrixX() const
```


### function matrixY

```cpp
inline const MatrixNi & matrixY() const
```


-------------------------------

Updated on 2026-07-21 at 18:47:52 +0000