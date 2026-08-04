---

![Diagram](images/structmodel_1_1_trial_def__inherit__graph.jpg)
title: model::TrialDef

---

# model::TrialDef



 [More...](#detailed-description)


`#include <TrialDef.h>`

Inherits from [model::TrialExpressionBase< TrialDef< T > >](structmodel_1_1_trial_expression_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_trial_def#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_trial_def#typedef-trialfunctiontype) >::[ElementType](structmodel_1_1_trial_def#typedef-elementtype) | **[ElementType](structmodel_1_1_trial_def#typedef-elementtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_trial_def#typedef-trialfunctiontype) >::[BaryType](structmodel_1_1_trial_def#typedef-barytype) | **[BaryType](structmodel_1_1_trial_def#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [rows](structmodel_1_1_trial_def#variable-rows), [dofPerElement](structmodel_1_1_trial_def#variable-dofperelement) > | **[ShapeFunctionMatrixType](structmodel_1_1_trial_def#typedef-shapefunctionmatrixtype)**  |
| typedef Eigen::Matrix< double, [rows](structmodel_1_1_trial_def#variable-rows), 1 > | **[EvalMatrixType](structmodel_1_1_trial_def#typedef-evalmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialDef](structmodel_1_1_trial_def#function-trialdef)**(const T & x) |
| | **[TrialDef](structmodel_1_1_trial_def#function-trialdef)**(T && x) |
| Eigen::Matrix< double, [rows](structmodel_1_1_trial_def#variable-rows), [dofPerElement](structmodel_1_1_trial_def#variable-dofperelement) > | **[sfm](structmodel_1_1_trial_def#function-sfm)**(const [ElementType](structmodel_1_1_trial_def#typedef-elementtype) & ele, const [BaryType](structmodel_1_1_trial_def#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_trial_def#variable-dim)**  |
| constexpr static int | **[dofPerElement](structmodel_1_1_trial_def#variable-dofperelement)**  |
| constexpr static int | **[rows](structmodel_1_1_trial_def#variable-rows)**  |
| constexpr static int | **[cols](structmodel_1_1_trial_def#variable-cols)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< T > | **[op](structmodel_1_1_trial_def#variable-op)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialDef< T > >](structmodel_1_1_trial_expression_base)**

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

Updated on 2026-08-04 at 19:20:26 +0000
