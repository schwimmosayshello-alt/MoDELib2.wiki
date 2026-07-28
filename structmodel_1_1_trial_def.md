---
title: model::TrialDef

---

# model::TrialDef



 [More...](#detailed-description)


`#include <TrialDef.h>`

Inherits from [model::TrialExpressionBase< TrialDef< T > >](Classes/structmodel_1_1_trial_expression_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_trial_def.md#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_trial_def.md#typedef-trialfunctiontype) >::[ElementType](Classes/structmodel_1_1_trial_def.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_trial_def.md#typedef-elementtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_trial_def.md#typedef-trialfunctiontype) >::[BaryType](Classes/structmodel_1_1_trial_def.md#typedef-barytype) | **[BaryType](Classes/structmodel_1_1_trial_def.md#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [rows](Classes/structmodel_1_1_trial_def.md#variable-rows), [dofPerElement](Classes/structmodel_1_1_trial_def.md#variable-dofperelement) > | **[ShapeFunctionMatrixType](Classes/structmodel_1_1_trial_def.md#typedef-shapefunctionmatrixtype)**  |
| typedef Eigen::Matrix< double, [rows](Classes/structmodel_1_1_trial_def.md#variable-rows), 1 > | **[EvalMatrixType](Classes/structmodel_1_1_trial_def.md#typedef-evalmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialDef](Classes/structmodel_1_1_trial_def.md#function-trialdef)**(const T & x) |
| | **[TrialDef](Classes/structmodel_1_1_trial_def.md#function-trialdef)**(T && x) |
| Eigen::Matrix< double, [rows](Classes/structmodel_1_1_trial_def.md#variable-rows), [dofPerElement](Classes/structmodel_1_1_trial_def.md#variable-dofperelement) > | **[sfm](Classes/structmodel_1_1_trial_def.md#function-sfm)**(const [ElementType](Classes/structmodel_1_1_trial_def.md#typedef-elementtype) & ele, const [BaryType](Classes/structmodel_1_1_trial_def.md#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_trial_def.md#variable-dim)**  |
| constexpr static int | **[dofPerElement](Classes/structmodel_1_1_trial_def.md#variable-dofperelement)**  |
| constexpr static int | **[rows](Classes/structmodel_1_1_trial_def.md#variable-rows)**  |
| constexpr static int | **[cols](Classes/structmodel_1_1_trial_def.md#variable-cols)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< T > | **[op](Classes/structmodel_1_1_trial_def.md#variable-op)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialDef< T > >](Classes/structmodel_1_1_trial_expression_base.md)**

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
struct model::TrialDef;
```

## Public Types Documentation

### typedef TrialFunctionType

```cpp
typedef T::TrialFunctionType model::TrialDef< T >::TrialFunctionType;
```


### typedef ElementType

```cpp
typedef TypeTraits<TrialFunctionType>::ElementType model::TrialDef< T >::ElementType;
```


### typedef BaryType

```cpp
typedef TypeTraits<TrialFunctionType>::BaryType model::TrialDef< T >::BaryType;
```


### typedef ShapeFunctionMatrixType

```cpp
typedef Eigen::Matrix<double,rows,dofPerElement> model::TrialDef< T >::ShapeFunctionMatrixType;
```


### typedef EvalMatrixType

```cpp
typedef Eigen::Matrix<double,rows,1> model::TrialDef< T >::EvalMatrixType;
```


## Public Functions Documentation

### function TrialDef

```cpp
inline TrialDef(
    const T & x
)
```


### function TrialDef

```cpp
inline TrialDef(
    T && x
)
```


### function sfm

```cpp
inline Eigen::Matrix< double, rows, dofPerElement > sfm(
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
static constexpr static int rows =(TrialFunctionType::dim*(TrialFunctionType::dim+1))/2;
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

Updated on 2026-07-28 at 14:46:03 +0000