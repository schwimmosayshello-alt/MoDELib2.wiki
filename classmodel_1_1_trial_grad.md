---
title: model::TrialGrad

---

# model::TrialGrad



 [More...](#detailed-description)


`#include <TrialGrad.h>`

Inherits from [model::TrialExpressionBase< TrialGrad< T > >](Classes/structmodel_1_1_trial_expression_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T::TrialFunctionType | **[TrialFunctionType](Classes/classmodel_1_1_trial_grad.md#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/classmodel_1_1_trial_grad.md#typedef-trialfunctiontype) >::[ElementType](Classes/classmodel_1_1_trial_grad.md#typedef-elementtype) | **[ElementType](Classes/classmodel_1_1_trial_grad.md#typedef-elementtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/classmodel_1_1_trial_grad.md#typedef-trialfunctiontype) >::[BaryType](Classes/classmodel_1_1_trial_grad.md#typedef-barytype) | **[BaryType](Classes/classmodel_1_1_trial_grad.md#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [rows](Classes/classmodel_1_1_trial_grad.md#variable-rows), [dofPerElement](Classes/classmodel_1_1_trial_grad.md#variable-dofperelement) > | **[ShapeFunctionMatrixType](Classes/classmodel_1_1_trial_grad.md#typedef-shapefunctionmatrixtype)**  |
| typedef Eigen::Matrix< double, [rows](Classes/classmodel_1_1_trial_grad.md#variable-rows), 1 > | **[EvalMatrixType](Classes/classmodel_1_1_trial_grad.md#typedef-evalmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialGrad](Classes/classmodel_1_1_trial_grad.md#function-trialgrad)**(const T & exp) |
| | **[TrialGrad](Classes/classmodel_1_1_trial_grad.md#function-trialgrad)**(T && exp) |
| [ShapeFunctionMatrixType](Classes/classmodel_1_1_trial_grad.md#typedef-shapefunctionmatrixtype) | **[sfm](Classes/classmodel_1_1_trial_grad.md#function-sfm)**(const [ElementType](Classes/classmodel_1_1_trial_grad.md#typedef-elementtype) & ele, const [BaryType](Classes/classmodel_1_1_trial_grad.md#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/classmodel_1_1_trial_grad.md#variable-dim)**  |
| constexpr static int | **[dofPerElement](Classes/classmodel_1_1_trial_grad.md#variable-dofperelement)**  |
| constexpr static int | **[rows](Classes/classmodel_1_1_trial_grad.md#variable-rows)**  |
| constexpr static int | **[cols](Classes/classmodel_1_1_trial_grad.md#variable-cols)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< T > | **[op](Classes/classmodel_1_1_trial_grad.md#variable-op)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialGrad< T > >](Classes/structmodel_1_1_trial_expression_base.md)**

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
template <typename T >
class model::TrialGrad;
```

## Public Types Documentation

### typedef TrialFunctionType

```cpp
typedef T::TrialFunctionType model::TrialGrad< T >::TrialFunctionType;
```


### typedef ElementType

```cpp
typedef TypeTraits<TrialFunctionType>::ElementType model::TrialGrad< T >::ElementType;
```


### typedef BaryType

```cpp
typedef TypeTraits<TrialFunctionType>::BaryType model::TrialGrad< T >::BaryType;
```


### typedef ShapeFunctionMatrixType

```cpp
typedef Eigen::Matrix<double,rows,dofPerElement> model::TrialGrad< T >::ShapeFunctionMatrixType;
```


### typedef EvalMatrixType

```cpp
typedef Eigen::Matrix<double,rows,1> model::TrialGrad< T >::EvalMatrixType;
```


## Public Functions Documentation

### function TrialGrad

```cpp
inline TrialGrad(
    const T & exp
)
```


### function TrialGrad

```cpp
inline TrialGrad(
    T && exp
)
```


### function sfm

```cpp
inline ShapeFunctionMatrixType sfm(
    const ElementType & ele,
    const BaryType & bary
) const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =TypeTraits<TrialFunctionType>::dim;
```


### variable dofPerElement

```cpp
static constexpr static int dofPerElement =TypeTraits<TrialFunctionType>::dofPerElement;
```


### variable rows

```cpp
static constexpr static int rows =TrialFunctionType::dim*T::rows;
```


### variable cols

```cpp
static constexpr static int cols =T::cols;
```


### variable op

```cpp
ExpressionRef< T > op;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000