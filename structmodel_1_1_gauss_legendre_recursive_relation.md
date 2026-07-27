---
title: model::GaussLegendreRecursiveRelation
summary: The P_n(x) = (2n-1)/n * x * P_(n-1) - (n-1)/n * P_(n-2) 

---

# model::GaussLegendreRecursiveRelation



The P_n(x) = (2n-1)/n * x * P_(n-1) - (n-1)/n * P_(n-2)  [More...](#detailed-description)


`#include <GaussLegendreRecursiveRelation.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| double | **[a](Classes/structmodel_1_1_gauss_legendre_recursive_relation.md#function-a)**(const int & n)<br>Class template defining the coefficients [A](Classes/class_a.md), [B](Classes/class_b.md) and [C](Classes/class_c.md) of the recursive relation for orthogonal Legendre polinomials: P_n(x) = (A_n*x+B_n) * P_(n-1) - C_n * P_(n-2)  |
| double | **[b](Classes/structmodel_1_1_gauss_legendre_recursive_relation.md#function-b)**(const int & n)<br>The coefficient b.  |
| double | **[c](Classes/structmodel_1_1_gauss_legendre_recursive_relation.md#function-c)**(const int & n)<br>The coefficient c.  |

## Detailed Description

```cpp
struct model::GaussLegendreRecursiveRelation;
```

The P_n(x) = (2n-1)/n * x * P_(n-1) - (n-1)/n * P_(n-2) 

gives: A_n = (2*n-1)/n B_n = 0 C_n = (n-1)/n

References: [1] Golub, G.H., and Welsch, J.H. 1969, "Calculation of Gauss Quadrature Rules", Mathematics of Computation, vol. 23, pp. 221–230.

[2] Press, W. et al. "Numerical Recipes", 3rd edition, p.188. 

## Public Functions Documentation

### function a

```cpp
static inline double a(
    const int & n
)
```

Class template defining the coefficients [A](Classes/class_a.md), [B](Classes/class_b.md) and [C](Classes/class_c.md) of the recursive relation for orthogonal Legendre polinomials: P_n(x) = (A_n*x+B_n) * P_(n-1) - C_n * P_(n-2) 

The coefficient a 


### function b

```cpp
static inline double b(
    const int & n
)
```

The coefficient b. 

### function c

```cpp
static inline double c(
    const int & n
)
```

The coefficient c. 

-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000