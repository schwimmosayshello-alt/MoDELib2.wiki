---

![Diagram](images/structmodel_1_1_linear_weak_diff__inherit__graph.jpg)
title: model::LinearWeakDiff
summary: A class template that performs the sum of two TrialExpressionBase. 

---

# model::LinearWeakDiff



[A](class_a) class template that performs the sum of two [TrialExpressionBase]().  [More...](#detailed-description)


`#include <LinearWeakDiff.h>`

Inherits from [model::LinearWeakExpression< LinearWeakDiff< T1, T2 > >](structmodel_1_1_linear_weak_expression)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T1::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_linear_weak_diff#typedef-trialfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearWeakDiff](structmodel_1_1_linear_weak_diff#function-linearweakdiff)**(const T1 & x, const T2 & y) |
| | **[LinearWeakDiff](structmodel_1_1_linear_weak_diff#function-linearweakdiff)**(T1 && x, const T2 & y) |
| | **[LinearWeakDiff](structmodel_1_1_linear_weak_diff#function-linearweakdiff)**(const T1 & x, T2 && y) |
| | **[LinearWeakDiff](structmodel_1_1_linear_weak_diff#function-linearweakdiff)**(T1 && x, T2 && y) |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > | **[globalVector](structmodel_1_1_linear_weak_diff#function-globalvector)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExpressionRef](classmodel_1_1_expression_ref)< T1 > | **[op1](structmodel_1_1_linear_weak_diff#variable-op1)** <br>first operand  |
| [ExpressionRef](classmodel_1_1_expression_ref)< T2 > | **[op2](structmodel_1_1_linear_weak_diff#variable-op2)** <br>second operand  |

## Additional inherited members

**Public Functions inherited from [model::LinearWeakExpression< LinearWeakDiff< T1, T2 > >](structmodel_1_1_linear_weak_expression)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_linear_weak_expression#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_linear_weak_expression#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_linear_weak_expression#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_linear_weak_expression#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_linear_weak_expression#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename T1 ,
typename T2 >
struct model::LinearWeakDiff;
```

[A](class_a) class template that performs the sum of two [TrialExpressionBase](). 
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

Updated on 2026-07-29 at 15:47:13 +0000
