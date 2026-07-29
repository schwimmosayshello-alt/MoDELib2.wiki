---

![Diagram](images/structmodel_1_1_bilinear_weak_sum__inherit__graph.jpg)
title: model::BilinearWeakSum
summary: A class template that performs the sum of two BilinearWeakExpression. 

---

# model::BilinearWeakSum



[A](class_a) class template that performs the sum of two [BilinearWeakExpression](structmodel_1_1_bilinear_weak_expression).  [More...](#detailed-description)


`#include <BilinearWeakSum.h>`

Inherits from [model::BilinearWeakExpression< BilinearWeakSum< T1, T2 > >](structmodel_1_1_bilinear_weak_expression)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T1::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_bilinear_weak_sum#typedef-trialfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BilinearWeakSum](structmodel_1_1_bilinear_weak_sum#function-bilinearweaksum)**(const T1 & x, const T2 & y) |
| | **[BilinearWeakSum](structmodel_1_1_bilinear_weak_sum#function-bilinearweaksum)**(T1 && x, const T2 & y) |
| | **[BilinearWeakSum](structmodel_1_1_bilinear_weak_sum#function-bilinearweaksum)**(const T1 & x, T2 && y) |
| | **[BilinearWeakSum](structmodel_1_1_bilinear_weak_sum#function-bilinearweaksum)**(T1 && x, T2 && y) |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Triplet< double > > | **[globalTriplets](structmodel_1_1_bilinear_weak_sum#function-globaltriplets)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExpressionRef](classmodel_1_1_expression_ref)< T1 > | **[op1](structmodel_1_1_bilinear_weak_sum#variable-op1)** <br>first operand  |
| [ExpressionRef](classmodel_1_1_expression_ref)< T2 > | **[op2](structmodel_1_1_bilinear_weak_sum#variable-op2)** <br>second operand  |

## Additional inherited members

**Public Functions inherited from [model::BilinearWeakExpression< BilinearWeakSum< T1, T2 > >](structmodel_1_1_bilinear_weak_expression)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_bilinear_weak_expression#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_bilinear_weak_expression#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_bilinear_weak_expression#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_bilinear_weak_expression#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_bilinear_weak_expression#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename T1 ,
typename T2 >
struct model::BilinearWeakSum;
```

[A](class_a) class template that performs the sum of two [BilinearWeakExpression](structmodel_1_1_bilinear_weak_expression). 
## Public Types Documentation

### typedef TrialFunctionType

```cpp
typedef T1::TrialFunctionType model::BilinearWeakSum< T1, T2 >::TrialFunctionType;
```


## Public Functions Documentation

### function BilinearWeakSum

```cpp
inline BilinearWeakSum(
    const T1 & x,
    const T2 & y
)
```


### function BilinearWeakSum

```cpp
inline BilinearWeakSum(
    T1 && x,
    const T2 & y
)
```


### function BilinearWeakSum

```cpp
inline BilinearWeakSum(
    const T1 & x,
    T2 && y
)
```


### function BilinearWeakSum

```cpp
inline BilinearWeakSum(
    T1 && x,
    T2 && y
)
```


### function globalTriplets

```cpp
inline std::vector< Eigen::Triplet< double > > globalTriplets() const
```


## Public Attributes Documentation

### variable op1

```cpp
ExpressionRef< T1 > op1;
```

first operand 

### variable op2

```cpp
ExpressionRef< T2 > op2;
```

second operand 

-------------------------------

Updated on 2026-07-29 at 15:38:55 +0000
