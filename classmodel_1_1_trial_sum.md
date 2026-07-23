---
title: model::TrialSum
summary: A class template that performs the sum of two TrialExpressionBase. 

---

# model::TrialSum



[A](Classes/class_a.md) class template that performs the sum of two [TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md).  [More...](#detailed-description)


`#include <TrialSum.h>`

Inherits from [model::TrialExpressionBase< TrialSum< T1, T2 > >](Classes/structmodel_1_1_trial_expression_base.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, [rows](Classes/classmodel_1_1_trial_sum.md#variable-rows), [TypeTraits](Classes/structmodel_1_1_type_traits.md)< _TrialFunctionType >::dofPerElement > | **[sfm](Classes/classmodel_1_1_trial_sum.md#function-sfm)**(const _ElementType & ele, const _BaryType & bary) |
| Eigen::Matrix< double, [rows](Classes/classmodel_1_1_trial_sum.md#variable-rows) *dim, dofPerElement > | **[sfmGrad](Classes/classmodel_1_1_trial_sum.md#function-sfmgrad)**(const _ElementType & ele, const _BaryType & bary) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](Classes/classmodel_1_1_trial_sum.md#variable-rows)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialSum< T1, T2 > >](Classes/structmodel_1_1_trial_expression_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md#function-trialexpressionbase)**() =default |
| | **[TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md#function-trialexpressionbase)**(const [TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md)< Derived > & other) =delete |
| | **[TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md#function-trialexpressionbase)**([TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md)< Derived > && other) =default |
| Derived & | **[derived](Classes/structmodel_1_1_trial_expression_base.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_trial_expression_base.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_trial_expression_base.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_trial_expression_base.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_trial_expression_base.md#function-operator-const-derived-&)**() const |
| [TrialDomainView](Classes/structmodel_1_1_trial_domain_view.md)< Derived, 0 > | **[onDomain](Classes/structmodel_1_1_trial_expression_base.md#function-ondomain)**() const |
| [TrialDomainView](Classes/structmodel_1_1_trial_domain_view.md)< Derived, 1 > | **[onBoundary](Classes/structmodel_1_1_trial_expression_base.md#function-onboundary)**() const |


## Detailed Description

```cpp
template <typename T1 ,
typename T2 >
class model::TrialSum;
```

[A](Classes/class_a.md) class template that performs the sum of two [TrialExpressionBase](Classes/structmodel_1_1_trial_expression_base.md). 
## Public Functions Documentation

### function sfm

```cpp
static inline Eigen::Matrix< double, rows, TypeTraits< _TrialFunctionType >::dofPerElement > sfm(
    const _ElementType & ele,
    const _BaryType & bary
)
```


elemthe element 

barythe barycentric cooridinate 

the sum of the shape-function-matrices of the operands, evaluated at bary on ele.


### function sfmGrad

```cpp
static inline Eigen::Matrix< double, rows *dim, dofPerElement > sfmGrad(
    const _ElementType & ele,
    const _BaryType & bary
)
```


elemthe element 

barythe barycentric cooridinate 

the sum of gradients of the shape-function-matrices of the operands, evaluated at bary on ele.


## Public Attributes Documentation

### variable rows

```cpp
static constexpr static int rows =T1::rows;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000