---
title: model::BilinearForm

---

# model::BilinearForm



 [More...](#detailed-description)


`#include <BilinearForm.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TestExpression](Classes/structmodel_1_1_test_expression.md)< T1 >::[TestExpressionType](Classes/structmodel_1_1_bilinear_form.md#typedef-testexpressiontype) | **[TestExpressionType](Classes/structmodel_1_1_bilinear_form.md#typedef-testexpressiontype)**  |
| typedef T2 | **[TrialExpressionType](Classes/structmodel_1_1_bilinear_form.md#typedef-trialexpressiontype)**  |
| typedef T2::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_bilinear_form.md#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_bilinear_form.md#typedef-trialfunctiontype) >::[ElementType](Classes/structmodel_1_1_bilinear_form.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_bilinear_form.md#typedef-elementtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_bilinear_form.md#typedef-trialfunctiontype) >::[BaryType](Classes/structmodel_1_1_bilinear_form.md#typedef-barytype) | **[BaryType](Classes/structmodel_1_1_bilinear_form.md#typedef-barytype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_bilinear_form.md#typedef-trialfunctiontype) >::[FiniteElementType](Classes/structmodel_1_1_bilinear_form.md#typedef-finiteelementtype) | **[FiniteElementType](Classes/structmodel_1_1_bilinear_form.md#typedef-finiteelementtype)**  |
| typedef Eigen::Matrix< double, [dofPerElement](Classes/structmodel_1_1_bilinear_form.md#variable-dofperelement), [dofPerElement](Classes/structmodel_1_1_bilinear_form.md#variable-dofperelement) > | **[ElementMatrixType](Classes/structmodel_1_1_bilinear_form.md#typedef-elementmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BilinearForm](Classes/structmodel_1_1_bilinear_form.md#function-bilinearform)**(const [TestExpression](Classes/structmodel_1_1_test_expression.md)< T1 > & testE, const T2 & trialE) |
| | **[BilinearForm](Classes/structmodel_1_1_bilinear_form.md#function-bilinearform)**([TestExpression](Classes/structmodel_1_1_test_expression.md)< T1 > && testE, const T2 & trialE) |
| | **[BilinearForm](Classes/structmodel_1_1_bilinear_form.md#function-bilinearform)**(const [TestExpression](Classes/structmodel_1_1_test_expression.md)< T1 > & testE, T2 && trialE) |
| | **[BilinearForm](Classes/structmodel_1_1_bilinear_form.md#function-bilinearform)**([TestExpression](Classes/structmodel_1_1_test_expression.md)< T1 > && testE, T2 && trialE) |
| [ElementMatrixType](Classes/structmodel_1_1_bilinear_form.md#typedef-elementmatrixtype) | **[operator()](Classes/structmodel_1_1_bilinear_form.md#function-operator())**(const [ElementType](Classes/structmodel_1_1_bilinear_form.md#typedef-elementtype) & ele, const [BaryType](Classes/structmodel_1_1_bilinear_form.md#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_bilinear_form.md#variable-dim)**  |
| constexpr static int | **[nodesPerElement](Classes/structmodel_1_1_bilinear_form.md#variable-nodesperelement)**  |
| constexpr static int | **[dofPerNode](Classes/structmodel_1_1_bilinear_form.md#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](Classes/structmodel_1_1_bilinear_form.md#variable-dofperelement)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< [TestExpression](Classes/structmodel_1_1_test_expression.md)< T1 > > | **[testExpr](Classes/structmodel_1_1_bilinear_form.md#variable-testexpr)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< [TrialExpressionType](Classes/structmodel_1_1_bilinear_form.md#typedef-trialexpressiontype) > | **[trialExpr](Classes/structmodel_1_1_bilinear_form.md#variable-trialexpr)**  |

## Detailed Description

```cpp
template <typename T1 ,
typename T2 >
struct model::BilinearForm;
```


[A](Classes/class_a.md) class template representing the product between a [TestExpression](Classes/structmodel_1_1_test_expression.md) and a TrialExpression. 

## Public Types Documentation

### typedef TestExpressionType

```cpp
typedef TestExpression<T1>::TestExpressionType model::BilinearForm< T1, T2 >::TestExpressionType;
```


### typedef TrialExpressionType

```cpp
typedef T2 model::BilinearForm< T1, T2 >::TrialExpressionType;
```


### typedef TrialFunctionType

```cpp
typedef T2::TrialFunctionType model::BilinearForm< T1, T2 >::TrialFunctionType;
```


### typedef ElementType

```cpp
typedef TypeTraits<TrialFunctionType>::ElementType model::BilinearForm< T1, T2 >::ElementType;
```


### typedef BaryType

```cpp
typedef TypeTraits<TrialFunctionType>::BaryType model::BilinearForm< T1, T2 >::BaryType;
```


### typedef FiniteElementType

```cpp
typedef TypeTraits<TrialFunctionType>::FiniteElementType model::BilinearForm< T1, T2 >::FiniteElementType;
```


### typedef ElementMatrixType

```cpp
typedef Eigen::Matrix<double,dofPerElement,dofPerElement> model::BilinearForm< T1, T2 >::ElementMatrixType;
```


## Public Functions Documentation

### function BilinearForm

```cpp
inline BilinearForm(
    const TestExpression< T1 > & testE,
    const T2 & trialE
)
```


### function BilinearForm

```cpp
inline BilinearForm(
    TestExpression< T1 > && testE,
    const T2 & trialE
)
```


### function BilinearForm

```cpp
inline BilinearForm(
    const TestExpression< T1 > & testE,
    T2 && trialE
)
```


### function BilinearForm

```cpp
inline BilinearForm(
    TestExpression< T1 > && testE,
    T2 && trialE
)
```


### function operator()

```cpp
inline ElementMatrixType operator()(
    const ElementType & ele,
    const BaryType & bary
) const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =TypeTraits<TrialFunctionType>::dim;
```


### variable nodesPerElement

```cpp
static constexpr static int nodesPerElement =TypeTraits<TrialFunctionType>::nodesPerElement;
```


### variable dofPerNode

```cpp
static constexpr static int dofPerNode =TypeTraits<TrialFunctionType>::dofPerNode;
```


### variable dofPerElement

```cpp
static constexpr static int dofPerElement =TypeTraits<TrialFunctionType>::dofPerElement;
```


### variable testExpr

```cpp
ExpressionRef< TestExpression< T1 > > testExpr;
```


### variable trialExpr

```cpp
ExpressionRef< TrialExpressionType > trialExpr;
```


-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000