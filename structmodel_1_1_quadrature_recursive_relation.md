---
title: model::QuadratureRecursiveRelation
summary: A static class template for generating quadrature abcsissas and weights for arbitrary-order and rule in dimension 1. 

---

# model::QuadratureRecursiveRelation



[A](Classes/class_a.md) static class template for generating quadrature abcsissas and weights for arbitrary-order and rule in dimension 1.  [More...](#detailed-description)


`#include <QuadratureRecursiveRelation.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@33](Classes/structmodel_1_1_quadrature_recursive_relation.md#enum-@33)** { dim =1} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename PolynomialType \> <br>Eigen::MatrixXd | **[abcsissasAndWeights](Classes/structmodel_1_1_quadrature_recursive_relation.md#function-abcsissasandweights)**(const int & qOrder) |

## Detailed Description

```cpp
struct model::QuadratureRecursiveRelation;
```

[A](Classes/class_a.md) static class template for generating quadrature abcsissas and weights for arbitrary-order and rule in dimension 1. 

For a given quadrature rule (eg. Gauss-Legendre, Gauss-Chebyshev...), abscissas and weights can be coputed from the coefficients of the recursive relation that define the orthogonal polynomials of that rule. Recursive relations are in the form: \[ P_n(x) = (A_n*x+B_n) * P_{n-1} - C_n * P_{n-2} \] The actual coefficients \(A_n\), \(B_n\) and \(C_n\)

References:

* [1] Golub, G.H., and Welsch, J.H. 1969, "Calculation of Gauss Quadrature Rules", Mathematics of Computation, vol. 23, pp. 221–230.
* [2] Press, W. et al. "Numerical Recipes", 3rd edition, p.188. 

## Public Types Documentation

### enum @33

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| dim | =1|   |




## Public Functions Documentation

### function abcsissasAndWeights

```cpp
template <typename PolynomialType >
static inline Eigen::MatrixXd abcsissasAndWeights(
    const int & qOrder
)
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000