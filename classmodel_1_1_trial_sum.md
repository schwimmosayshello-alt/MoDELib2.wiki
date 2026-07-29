---

![Diagram](images/classmodel_1_1_trial_sum__inherit__graph.jpg)
title: model::TrialSum
summary: A class template that performs the sum of two TrialExpressionBase. 

---

# model::TrialSum



[A](class_a) class template that performs the sum of two [TrialExpressionBase](structmodel_1_1_trial_expression_base).  [More...](#detailed-description)


`#include <TrialSum.h>`

Inherits from [model::TrialExpressionBase< TrialSum< T1, T2 > >](structmodel_1_1_trial_expression_base)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, [rows](classmodel_1_1_trial_sum#variable-rows), [TypeTraits](structmodel_1_1_type_traits)< _TrialFunctionType >::dofPerElement > | **[sfm](classmodel_1_1_trial_sum#function-sfm)**(const _ElementType & ele, const _BaryType & bary) |
| Eigen::Matrix< double, [rows](classmodel_1_1_trial_sum#variable-rows) *dim, dofPerElement > | **[sfmGrad](classmodel_1_1_trial_sum#function-sfmgrad)**(const _ElementType & ele, const _BaryType & bary) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](classmodel_1_1_trial_sum#variable-rows)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialSum< T1, T2 > >](structmodel_1_1_trial_expression_base)**

|                | Name           |
| -------------- | -------------- |
| | **[TrialExpressionBase](structmodel_1_1_trial_expression_base#function-trialexpressionbase)**() =default |
| | **[TrialExpressionBase](structmodel_1_1_trial_expression_base#function-trialexpressionbase)**(const [TrialExpressionBase](structmodel_1_1_trial_expression_base)< Derived > & other) =delete |
| | **[TrialExpressionBase](structmodel_1_1_trial_expression_base#function-trialexpressionbase)**([TrialExpressionBase](structmodel_1_1_trial_expression_base)< Derived > && other) =default |
| Derived & | **[derived](structmodel_1_1_trial_expression_base#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_trial_expression_base#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_trial_expression_base#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_trial_expression_base#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_trial_expression_base#function-operator-const-derived-&)**() const |
| [TrialDomainView](structmodel_1_1_trial_domain_view)< Derived, 0 > | **[onDomain](structmodel_1_1_trial_expression_base#function-ondomain)**() const |
| [TrialDomainView](structmodel_1_1_trial_domain_view)< Derived, 1 > | **[onBoundary](structmodel_1_1_trial_expression_base#function-onboundary)**() const |


## Detailed Description

```cpp
template <typename T1 ,
typename T2 >
class model::TrialSum;
```

[A](class_a) class template that performs the sum of two [TrialExpressionBase](structmodel_1_1_trial_expression_base). 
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

Updated on 2026-07-29 at 15:48:48 +0000
