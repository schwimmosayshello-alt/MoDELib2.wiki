---

![Diagram](images/classmodel_1_1_rational_orthogonal_approximation__coll__graph.jpg)
title: model::RationalOrthogonalApproximation

---

# model::RationalOrthogonalApproximation



 [More...](#detailed-description)


`#include <RationalOrthogonalApproximation.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RationalOrthogonalApproximation](classmodel_1_1_rational_orthogonal_approximation#function-rationalorthogonalapproximation)**(const double & angle, const Eigen::Matrix< double, 3, 1 > & axis, const long int & maxDen) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< long int, 3, 3 > & | **[m](classmodel_1_1_rational_orthogonal_approximation#variable-m)**  |
| const long int & | **[den](classmodel_1_1_rational_orthogonal_approximation#variable-den)**  |

## Detailed Description

```cpp
class model::RationalOrthogonalApproximation;
```


[A](class_a) quaternion-based implementation of the rational approximations of an orthogonal matrix representing a rotation.

Implementation from [1] [Rational](classmodel_1_1_rational) orthogonal approximations to orthogonal matrices Victor J. Milenkovic, Veljko Milenkovic Computational Geometry 7 (1997) 25-35 

## Public Functions Documentation

### function RationalOrthogonalApproximation

```cpp
RationalOrthogonalApproximation(
    const double & angle,
    const Eigen::Matrix< double, 3, 1 > & axis,
    const long int & maxDen
)
```


## Public Attributes Documentation

### variable m

```cpp
const Eigen::Matrix< long int, 3, 3 > & m;
```


### variable den

```cpp
const long int & den;
```


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
