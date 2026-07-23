---
title: model::LinearWeakDiff
summary: A class template that performs the sum of two TrialExpressionBase. 

---

# model::LinearWeakDiff



[A](Classes/class_a.md) class template that performs the sum of two [TrialExpressionBase]().  [More...](#detailed-description)


`#include <LinearWeakDiff.h>`

Inherits from [model::LinearWeakExpression< LinearWeakDiff< T1, T2 > >](Classes/structmodel_1_1_linear_weak_expression.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T1::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_linear_weak_diff.md#typedef-trialfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearWeakDiff](Classes/structmodel_1_1_linear_weak_diff.md#function-linearweakdiff)**(const T1 & x, const T2 & y) |
| | **[LinearWeakDiff](Classes/structmodel_1_1_linear_weak_diff.md#function-linearweakdiff)**(T1 && x, const T2 & y) |
| | **[LinearWeakDiff](Classes/structmodel_1_1_linear_weak_diff.md#function-linearweakdiff)**(const T1 & x, T2 && y) |
| | **[LinearWeakDiff](Classes/structmodel_1_1_linear_weak_diff.md#function-linearweakdiff)**(T1 && x, T2 && y) |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > | **[globalVector](Classes/structmodel_1_1_linear_weak_diff.md#function-globalvector)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< T1 > | **[op1](Classes/structmodel_1_1_linear_weak_diff.md#variable-op1)** <br>first operand  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< T2 > | **[op2](Classes/structmodel_1_1_linear_weak_diff.md#variable-op2)** <br>second operand  |

## Additional inherited members

**Public Functions inherited from [model::LinearWeakExpression< LinearWeakDiff< T1, T2 > >](Classes/structmodel_1_1_linear_weak_expression.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_linear_weak_expression.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_linear_weak_expression.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_linear_weak_expression.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_linear_weak_expression.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_linear_weak_expression.md#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename T1 ,
typename T2 >
struct model::LinearWeakDiff;
```

[A](Classes/class_a.md) class template that performs the sum of two [TrialExpressionBase](). 
## Public Types Documentation

### typedef TrialFunctionType

```cpp
typedef T1::TrialFunctionType model::LinearWeakDiff< T1, T2 >::TrialFunctionType;
```


## Public Functions Documentation

### function LinearWeakDiff

```cpp
inline LinearWeakDiff(
    const T1 & x,
    const T2 & y
)
```


### function LinearWeakDiff

```cpp
inline LinearWeakDiff(
    T1 && x,
    const T2 & y
)
```


### function LinearWeakDiff

```cpp
inline LinearWeakDiff(
    const T1 & x,
    T2 && y
)
```


### function LinearWeakDiff

```cpp
inline LinearWeakDiff(
    T1 && x,
    T2 && y
)
```


### function globalVector

```cpp
inline Eigen::Matrix< double, Eigen::Dynamic, 1 > globalVector() const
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

Updated on 2026-07-23 at 17:38:50 +0000