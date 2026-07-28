---
title: model::LinearForm

---

# model::LinearForm



 [More...](#detailed-description)


`#include <LinearForm.h>`

Inherits from [model::LinearWeakExpression< LinearForm< TestType, EvalType > >](Classes/structmodel_1_1_linear_weak_expression.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef TestType::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_linear_form.md#typedef-trialfunctiontype)**  |
| typedef [LinearForm](Classes/structmodel_1_1_linear_form.md)< TestType, EvalType > | **[LinearFormType](Classes/structmodel_1_1_linear_form.md#typedef-linearformtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_linear_form.md#typedef-trialfunctiontype) >::[ElementType](Classes/structmodel_1_1_linear_form.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_linear_form.md#typedef-elementtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_linear_form.md#typedef-trialfunctiontype) >::[BaryType](Classes/structmodel_1_1_linear_form.md#typedef-barytype) | **[BaryType](Classes/structmodel_1_1_linear_form.md#typedef-barytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearForm](Classes/structmodel_1_1_linear_form.md#function-linearform)**(const [TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > & test, const EvalType & eval) |
| | **[LinearForm](Classes/structmodel_1_1_linear_form.md#function-linearform)**([TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > && test, const EvalType & eval) |
| | **[LinearForm](Classes/structmodel_1_1_linear_form.md#function-linearform)**(const [TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > & test, EvalType && eval) |
| | **[LinearForm](Classes/structmodel_1_1_linear_form.md#function-linearform)**([TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > && test, EvalType && eval) |
| Eigen::Matrix< double, [dofPerElement](Classes/structmodel_1_1_linear_form.md#variable-dofperelement), [evalCols](Classes/structmodel_1_1_linear_form.md#variable-evalcols) > | **[operator()](Classes/structmodel_1_1_linear_form.md#function-operator())**(const [ElementType](Classes/structmodel_1_1_linear_form.md#typedef-elementtype) & ele, const [BaryType](Classes/structmodel_1_1_linear_form.md#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[evalCols](Classes/structmodel_1_1_linear_form.md#variable-evalcols)**  |
| constexpr static int | **[dim](Classes/structmodel_1_1_linear_form.md#variable-dim)**  |
| constexpr static int | **[dofPerNode](Classes/structmodel_1_1_linear_form.md#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](Classes/structmodel_1_1_linear_form.md#variable-dofperelement)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< [TestExpression](Classes/structmodel_1_1_test_expression.md)< TestType > > | **[testExp](Classes/structmodel_1_1_linear_form.md#variable-testexp)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< EvalType > | **[evalExp](Classes/structmodel_1_1_linear_form.md#variable-evalexp)**  |

## Additional inherited members

**Public Functions inherited from [model::LinearWeakExpression< LinearForm< TestType, EvalType > >](Classes/structmodel_1_1_linear_weak_expression.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_linear_weak_expression.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_linear_weak_expression.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_linear_weak_expression.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_linear_weak_expression.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_linear_weak_expression.md#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename TestType ,
typename EvalType >
struct model::LinearForm;
```

## Public Types Documentation

### typedef TrialFunctionType

```cpp
typedef TestType::TrialFunctionType model::LinearForm< TestType, EvalType >::TrialFunctionType;
```


### typedef LinearFormType

```cpp
typedef LinearForm<TestType,EvalType> model::LinearForm< TestType, EvalType >::LinearFormType;
```


### typedef ElementType

```cpp
typedef TypeTraits<TrialFunctionType>::ElementType model::LinearForm< TestType, EvalType >::ElementType;
```


### typedef BaryType

```cpp
typedef TypeTraits<TrialFunctionType>::BaryType model::LinearForm< TestType, EvalType >::BaryType;
```


## Public Functions Documentation

### function LinearForm

```cpp
inline LinearForm(
    const TestExpression< TestType > & test,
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


### variable testExp

```cpp
ExpressionRef< TestExpression< TestType > > testExp;
```


### variable evalExp

```cpp
ExpressionRef< EvalType > evalExp;
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000