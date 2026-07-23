---
title: model::LinearConstraint

---

# model::LinearConstraint



 [More...](#detailed-description)


`#include <LinearConstraint_FIXME.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef TrialType::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_linear_constraint.md#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_linear_constraint.md#typedef-trialfunctiontype) >::[ElementType](Classes/structmodel_1_1_linear_constraint.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_linear_constraint.md#typedef-elementtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_linear_constraint.md#typedef-trialfunctiontype) >::[BaryType](Classes/structmodel_1_1_linear_constraint.md#typedef-barytype) | **[BaryType](Classes/structmodel_1_1_linear_constraint.md#typedef-barytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearConstraint](Classes/structmodel_1_1_linear_constraint.md#function-linearconstraint)**(const [EvalFunction](Classes/structmodel_1_1_eval_function.md)< EvalType > & eval, const EvalType & eval) |
| | **[LinearForm](Classes/structmodel_1_1_linear_constraint.md#function-linearform)**([TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > && test, const EvalType & eval) |
| | **[LinearForm](Classes/structmodel_1_1_linear_constraint.md#function-linearform)**(const [TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > & test, EvalType && eval) |
| | **[LinearForm](Classes/structmodel_1_1_linear_constraint.md#function-linearform)**([TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > && test, EvalType && eval) |
| Eigen::Matrix< double, [dofPerElement](Classes/structmodel_1_1_linear_constraint.md#variable-dofperelement), [evalCols](Classes/structmodel_1_1_linear_constraint.md#variable-evalcols) > | **[operator()](Classes/structmodel_1_1_linear_constraint.md#function-operator())**(const [ElementType](Classes/structmodel_1_1_linear_constraint.md#typedef-elementtype) & ele, const [BaryType](Classes/structmodel_1_1_linear_constraint.md#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[evalCols](Classes/structmodel_1_1_linear_constraint.md#variable-evalcols)**  |
| constexpr static int | **[dim](Classes/structmodel_1_1_linear_constraint.md#variable-dim)**  |
| constexpr static int | **[dofPerNode](Classes/structmodel_1_1_linear_constraint.md#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](Classes/structmodel_1_1_linear_constraint.md#variable-dofperelement)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< EvalType > | **[evalExp](Classes/structmodel_1_1_linear_constraint.md#variable-evalexp)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< TrialType > | **[trialExp](Classes/structmodel_1_1_linear_constraint.md#variable-trialexp)**  |

## Detailed Description

```cpp
template <typename EvalType ,
typename TrialType >
struct model::LinearConstraint;
```

## Public Types Documentation

### typedef TrialFunctionType

```cpp
typedef TrialType::TrialFunctionType model::LinearConstraint< EvalType, TrialType >::TrialFunctionType;
```


### typedef ElementType

```cpp
typedef TypeTraits<TrialFunctionType>::ElementType model::LinearConstraint< EvalType, TrialType >::ElementType;
```


### typedef BaryType

```cpp
typedef TypeTraits<TrialFunctionType>::BaryType model::LinearConstraint< EvalType, TrialType >::BaryType;
```


## Public Functions Documentation

### function LinearConstraint

```cpp
inline LinearConstraint(
    const EvalFunction< EvalType > & eval,
    const EvalType & eval
)
```


### function LinearForm

```cpp
inline LinearForm(
    TestExpression< TestType > && test,
    const EvalType & eval
)
```


### function LinearForm

```cpp
inline LinearForm(
    const TestExpression< TestType > & test,
    EvalType && eval
)
```


### function LinearForm

```cpp
inline LinearForm(
    TestExpression< TestType > && test,
    EvalType && eval
)
```


### function operator()

```cpp
inline Eigen::Matrix< double, dofPerElement, evalCols > operator()(
    const ElementType & ele,
    const BaryType & bary
) const
```


## Public Attributes Documentation

### variable evalCols

```cpp
static constexpr static int evalCols =EvalType::cols;
```


### variable dim

```cpp
static constexpr static int dim =TypeTraits< TrialFunctionType>::dim;
```


### variable dofPerNode

```cpp
static constexpr static int dofPerNode =TypeTraits< TrialFunctionType>::dofPerNode;
```


### variable dofPerElement

```cpp
static constexpr static int dofPerElement =TypeTraits< TrialFunctionType>::dofPerElement;
```


### variable evalExp

```cpp
ExpressionRef< EvalType > evalExp;
```


### variable trialExp

```cpp
ExpressionRef< TrialType > trialExp;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000