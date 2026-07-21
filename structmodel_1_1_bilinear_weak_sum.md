---
title: model::BilinearWeakSum
summary: A class template that performs the sum of two BilinearWeakExpression. 

---

# model::BilinearWeakSum



[A](Classes/class_a.md) class template that performs the sum of two [BilinearWeakExpression](Classes/structmodel_1_1_bilinear_weak_expression.md).  [More...](#detailed-description)


`#include <BilinearWeakSum.h>`

Inherits from [model::BilinearWeakExpression< BilinearWeakSum< T1, T2 > >](Classes/structmodel_1_1_bilinear_weak_expression.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T1::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_bilinear_weak_sum.md#typedef-trialfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BilinearWeakSum](Classes/structmodel_1_1_bilinear_weak_sum.md#function-bilinearweaksum)**(const T1 & x, const T2 & y) |
| | **[BilinearWeakSum](Classes/structmodel_1_1_bilinear_weak_sum.md#function-bilinearweaksum)**(T1 && x, const T2 & y) |
| | **[BilinearWeakSum](Classes/structmodel_1_1_bilinear_weak_sum.md#function-bilinearweaksum)**(const T1 & x, T2 && y) |
| | **[BilinearWeakSum](Classes/structmodel_1_1_bilinear_weak_sum.md#function-bilinearweaksum)**(T1 && x, T2 && y) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Triplet< double > > | **[globalTriplets](Classes/structmodel_1_1_bilinear_weak_sum.md#function-globaltriplets)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< T1 > | **[op1](Classes/structmodel_1_1_bilinear_weak_sum.md#variable-op1)** <br>first operand  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< T2 > | **[op2](Classes/structmodel_1_1_bilinear_weak_sum.md#variable-op2)** <br>second operand  |

## Additional inherited members

**Public Functions inherited from [model::BilinearWeakExpression< BilinearWeakSum< T1, T2 > >](Classes/structmodel_1_1_bilinear_weak_expression.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_bilinear_weak_expression.md#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename T1 ,
typename T2 >
struct model::BilinearWeakSum;
```

[A](Classes/class_a.md) class template that performs the sum of two [BilinearWeakExpression](Classes/structmodel_1_1_bilinear_weak_expression.md). 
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

Updated on 2026-07-21 at 18:38:10 +0000