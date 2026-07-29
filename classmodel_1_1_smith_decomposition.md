---

![Diagram](images/classmodel_1_1_smith_decomposition__coll__graph.jpg)
title: model::SmithDecomposition

---

# model::SmithDecomposition



 [More...](#detailed-description)


`#include <SmithDecomposition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SmithDecomposition](classmodel_1_1_smith_decomposition#function-smithdecomposition)**(const MatrixNi & A) |
| const MatrixNi & | **[matrixU](classmodel_1_1_smith_decomposition#function-matrixu)**() const |
| const MatrixNi & | **[matrixD](classmodel_1_1_smith_decomposition#function-matrixd)**() const |
| const MatrixNi & | **[matrixV](classmodel_1_1_smith_decomposition#function-matrixv)**() const |
| const MatrixNi & | **[matrixX](classmodel_1_1_smith_decomposition#function-matrixx)**() const |
| const MatrixNi & | **[matrixY](classmodel_1_1_smith_decomposition#function-matrixy)**() const |

## Detailed Description

```cpp
template <int N>
class model::SmithDecomposition;
```


Class template which computes the Smith normal (or canonical) form of a square matrix of integers [A](class_a).

The decomposition is: [A](class_a)=X*D*Y where X and Y are unimodular integers matrices [D](class_d) is a diagonal ingeter matrix such that [D(k,k)](class_d) divides [D](class_d)(k+1,k+1) The class also computes the matrices U and V such that [D](class_d)=U*A*V where U=inv(X) and V=inv(Y) are also unimodular integer matrices. 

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

Updated on 2026-07-29 at 15:38:56 +0000
