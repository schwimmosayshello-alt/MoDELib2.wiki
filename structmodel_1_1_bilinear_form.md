---

![Diagram](images/structmodel_1_1_bilinear_form__coll__graph.jpg)
title: model::BilinearForm

---

# model::BilinearForm



 [More...](#detailed-description)


`#include <BilinearForm.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TestExpression](structmodel_1_1_test_expression)< T1 >::[TestExpressionType](structmodel_1_1_bilinear_form#typedef-testexpressiontype) | **[TestExpressionType](structmodel_1_1_bilinear_form#typedef-testexpressiontype)**  |
| typedef T2 | **[TrialExpressionType](structmodel_1_1_bilinear_form#typedef-trialexpressiontype)**  |
| typedef T2::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_bilinear_form#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_bilinear_form#typedef-trialfunctiontype) >::[ElementType](structmodel_1_1_bilinear_form#typedef-elementtype) | **[ElementType](structmodel_1_1_bilinear_form#typedef-elementtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_bilinear_form#typedef-trialfunctiontype) >::[BaryType](structmodel_1_1_bilinear_form#typedef-barytype) | **[BaryType](structmodel_1_1_bilinear_form#typedef-barytype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_bilinear_form#typedef-trialfunctiontype) >::[FiniteElementType](structmodel_1_1_bilinear_form#typedef-finiteelementtype) | **[FiniteElementType](structmodel_1_1_bilinear_form#typedef-finiteelementtype)**  |
| typedef Eigen::Matrix< double, [dofPerElement](structmodel_1_1_bilinear_form#variable-dofperelement), [dofPerElement](structmodel_1_1_bilinear_form#variable-dofperelement) > | **[ElementMatrixType](structmodel_1_1_bilinear_form#typedef-elementmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BilinearForm](structmodel_1_1_bilinear_form#function-bilinearform)**(const [TestExpression](structmodel_1_1_test_expression)< T1 > & testE, const T2 & trialE) |
| | **[BilinearForm](structmodel_1_1_bilinear_form#function-bilinearform)**([TestExpression](structmodel_1_1_test_expression)< T1 > && testE, const T2 & trialE) |
| | **[BilinearForm](structmodel_1_1_bilinear_form#function-bilinearform)**(const [TestExpression](structmodel_1_1_test_expression)< T1 > & testE, T2 && trialE) |
| | **[BilinearForm](structmodel_1_1_bilinear_form#function-bilinearform)**([TestExpression](structmodel_1_1_test_expression)< T1 > && testE, T2 && trialE) |
| [ElementMatrixType](structmodel_1_1_bilinear_form#typedef-elementmatrixtype) | **[operator()](structmodel_1_1_bilinear_form#function-operator())**(const [ElementType](structmodel_1_1_bilinear_form#typedef-elementtype) & ele, const [BaryType](structmodel_1_1_bilinear_form#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_bilinear_form#variable-dim)**  |
| constexpr static int | **[nodesPerElement](structmodel_1_1_bilinear_form#variable-nodesperelement)**  |
| constexpr static int | **[dofPerNode](structmodel_1_1_bilinear_form#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](structmodel_1_1_bilinear_form#variable-dofperelement)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< [TestExpression](structmodel_1_1_test_expression)< T1 > > | **[testExpr](structmodel_1_1_bilinear_form#variable-testexpr)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< [TrialExpressionType](structmodel_1_1_bilinear_form#typedef-trialexpressiontype) > | **[trialExpr](structmodel_1_1_bilinear_form#variable-trialexpr)**  |

## Detailed Description

```cpp
template <typename T1 ,
typename T2 >
struct model::BilinearForm;
```


[A](class_a) class template representing the product between a [TestExpression](structmodel_1_1_test_expression) and a TrialExpression. 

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

Updated on 2026-07-29 at 15:38:55 +0000
