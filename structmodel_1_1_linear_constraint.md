---

![Diagram](images/structmodel_1_1_linear_constraint__coll__graph.jpg)
title: model::LinearConstraint

---

# model::LinearConstraint



 [More...](#detailed-description)


`#include <LinearConstraint_FIXME.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef TrialType::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_linear_constraint#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_linear_constraint#typedef-trialfunctiontype) >::[ElementType](structmodel_1_1_linear_constraint#typedef-elementtype) | **[ElementType](structmodel_1_1_linear_constraint#typedef-elementtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_linear_constraint#typedef-trialfunctiontype) >::[BaryType](structmodel_1_1_linear_constraint#typedef-barytype) | **[BaryType](structmodel_1_1_linear_constraint#typedef-barytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearConstraint](structmodel_1_1_linear_constraint#function-linearconstraint)**(const [EvalFunction](structmodel_1_1_eval_function)< EvalType > & eval, const EvalType & eval) |
| | **[LinearForm](structmodel_1_1_linear_constraint#function-linearform)**([TestExpression](structmodel_1_1_test_expression)< TestType > && test, const EvalType & eval) |
| | **[LinearForm](structmodel_1_1_linear_constraint#function-linearform)**(const [TestExpression](structmodel_1_1_test_expression)< TestType > & test, EvalType && eval) |
| | **[LinearForm](structmodel_1_1_linear_constraint#function-linearform)**([TestExpression](structmodel_1_1_test_expression)< TestType > && test, EvalType && eval) |
| Eigen::Matrix< double, [dofPerElement](structmodel_1_1_linear_constraint#variable-dofperelement), [evalCols](structmodel_1_1_linear_constraint#variable-evalcols) > | **[operator()](structmodel_1_1_linear_constraint#function-operator())**(const [ElementType](structmodel_1_1_linear_constraint#typedef-elementtype) & ele, const [BaryType](structmodel_1_1_linear_constraint#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[evalCols](structmodel_1_1_linear_constraint#variable-evalcols)**  |
| constexpr static int | **[dim](structmodel_1_1_linear_constraint#variable-dim)**  |
| constexpr static int | **[dofPerNode](structmodel_1_1_linear_constraint#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](structmodel_1_1_linear_constraint#variable-dofperelement)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< EvalType > | **[evalExp](structmodel_1_1_linear_constraint#variable-evalexp)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< TrialType > | **[trialExp](structmodel_1_1_linear_constraint#variable-trialexp)**  |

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

Updated on 2026-08-12 at 16:12:46 +0000
