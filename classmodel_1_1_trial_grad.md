---

![Diagram](images/classmodel_1_1_trial_grad__inherit__graph.jpg)
title: model::TrialGrad

---

# model::TrialGrad



 [More...](#detailed-description)


`#include <TrialGrad.h>`

Inherits from [model::TrialExpressionBase< TrialGrad< T > >](structmodel_1_1_trial_expression_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T::TrialFunctionType | **[TrialFunctionType](classmodel_1_1_trial_grad#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](classmodel_1_1_trial_grad#typedef-trialfunctiontype) >::[ElementType](classmodel_1_1_trial_grad#typedef-elementtype) | **[ElementType](classmodel_1_1_trial_grad#typedef-elementtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](classmodel_1_1_trial_grad#typedef-trialfunctiontype) >::[BaryType](classmodel_1_1_trial_grad#typedef-barytype) | **[BaryType](classmodel_1_1_trial_grad#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [rows](classmodel_1_1_trial_grad#variable-rows), [dofPerElement](classmodel_1_1_trial_grad#variable-dofperelement) > | **[ShapeFunctionMatrixType](classmodel_1_1_trial_grad#typedef-shapefunctionmatrixtype)**  |
| typedef Eigen::Matrix< double, [rows](classmodel_1_1_trial_grad#variable-rows), 1 > | **[EvalMatrixType](classmodel_1_1_trial_grad#typedef-evalmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialGrad](classmodel_1_1_trial_grad#function-trialgrad)**(const T & exp) |
| | **[TrialGrad](classmodel_1_1_trial_grad#function-trialgrad)**(T && exp) |
| [ShapeFunctionMatrixType](classmodel_1_1_trial_grad#typedef-shapefunctionmatrixtype) | **[sfm](classmodel_1_1_trial_grad#function-sfm)**(const [ElementType](classmodel_1_1_trial_grad#typedef-elementtype) & ele, const [BaryType](classmodel_1_1_trial_grad#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](classmodel_1_1_trial_grad#variable-dim)**  |
| constexpr static int | **[dofPerElement](classmodel_1_1_trial_grad#variable-dofperelement)**  |
| constexpr static int | **[rows](classmodel_1_1_trial_grad#variable-rows)**  |
| constexpr static int | **[cols](classmodel_1_1_trial_grad#variable-cols)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< T > | **[op](classmodel_1_1_trial_grad#variable-op)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialGrad< T > >](structmodel_1_1_trial_expression_base)**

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

Updated on 2026-08-12 at 16:16:26 +0000
