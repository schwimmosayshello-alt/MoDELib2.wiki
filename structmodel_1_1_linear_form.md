---

![Diagram](images/structmodel_1_1_linear_form__inherit__graph.jpg)
title: model::LinearForm

---

# model::LinearForm



 [More...](#detailed-description)


`#include <LinearForm.h>`

Inherits from [model::LinearWeakExpression< LinearForm< TestType, EvalType > >](structmodel_1_1_linear_weak_expression)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef TestType::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_linear_form#typedef-trialfunctiontype)**  |
| typedef [LinearForm](structmodel_1_1_linear_form)< TestType, EvalType > | **[LinearFormType](structmodel_1_1_linear_form#typedef-linearformtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_linear_form#typedef-trialfunctiontype) >::[ElementType](structmodel_1_1_linear_form#typedef-elementtype) | **[ElementType](structmodel_1_1_linear_form#typedef-elementtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_linear_form#typedef-trialfunctiontype) >::[BaryType](structmodel_1_1_linear_form#typedef-barytype) | **[BaryType](structmodel_1_1_linear_form#typedef-barytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearForm](structmodel_1_1_linear_form#function-linearform)**(const [TestExpression](structmodel_1_1_test_expression)< TestType > & test, const EvalType & eval) |
| | **[LinearForm](structmodel_1_1_linear_form#function-linearform)**([TestExpression](structmodel_1_1_test_expression)< TestType > && test, const EvalType & eval) |
| | **[LinearForm](structmodel_1_1_linear_form#function-linearform)**(const [TestExpression](structmodel_1_1_test_expression)< TestType > & test, EvalType && eval) |
| | **[LinearForm](structmodel_1_1_linear_form#function-linearform)**([TestExpression](structmodel_1_1_test_expression)< TestType > && test, EvalType && eval) |
| Eigen::Matrix< double, [dofPerElement](structmodel_1_1_linear_form#variable-dofperelement), [evalCols](structmodel_1_1_linear_form#variable-evalcols) > | **[operator()](structmodel_1_1_linear_form#function-operator())**(const [ElementType](structmodel_1_1_linear_form#typedef-elementtype) & ele, const [BaryType](structmodel_1_1_linear_form#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[evalCols](structmodel_1_1_linear_form#variable-evalcols)**  |
| constexpr static int | **[dim](structmodel_1_1_linear_form#variable-dim)**  |
| constexpr static int | **[dofPerNode](structmodel_1_1_linear_form#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](structmodel_1_1_linear_form#variable-dofperelement)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< [TestExpression](structmodel_1_1_test_expression)< TestType > > | **[testExp](structmodel_1_1_linear_form#variable-testexp)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< EvalType > | **[evalExp](structmodel_1_1_linear_form#variable-evalexp)**  |

## Additional inherited members

**Public Functions inherited from [model::LinearWeakExpression< LinearForm< TestType, EvalType > >](structmodel_1_1_linear_weak_expression)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_linear_weak_expression#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_linear_weak_expression#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_linear_weak_expression#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_linear_weak_expression#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_linear_weak_expression#function-operator-const-derived-&)**() const |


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

Updated on 2026-08-04 at 20:14:33 +0000
