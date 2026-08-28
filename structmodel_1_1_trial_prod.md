---

![Diagram](images/structmodel_1_1_trial_prod__inherit__graph.jpg)
title: model::TrialProd

---

# model::TrialProd



 [More...](#detailed-description)


`#include <TrialProd.h>`

Inherits from [model::TrialExpressionBase< TrialProd< T1, T2 > >](structmodel_1_1_trial_expression_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T2::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_trial_prod#typedef-trialfunctiontype)**  |
| typedef [TrialBase](classmodel_1_1_trial_base)< [TrialFunctionType](structmodel_1_1_trial_prod#typedef-trialfunctiontype) > | **[TrialBaseType](structmodel_1_1_trial_prod#typedef-trialbasetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_trial_prod#typedef-trialfunctiontype) >::[ElementType](structmodel_1_1_trial_prod#typedef-elementtype) | **[ElementType](structmodel_1_1_trial_prod#typedef-elementtype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_trial_prod#typedef-trialfunctiontype) >::[BaryType](structmodel_1_1_trial_prod#typedef-barytype) | **[BaryType](structmodel_1_1_trial_prod#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [rows](structmodel_1_1_trial_prod#variable-rows), [dofPerElement](structmodel_1_1_trial_prod#variable-dofperelement) > | **[ShapeFunctionMatrixType](structmodel_1_1_trial_prod#typedef-shapefunctionmatrixtype)**  |
| typedef Eigen::Matrix< double, [rows](structmodel_1_1_trial_prod#variable-rows) *[dim](structmodel_1_1_trial_prod#variable-dim), [dofPerElement](structmodel_1_1_trial_prod#variable-dofperelement) > | **[ShapeFunctionGradMatrixType](structmodel_1_1_trial_prod#typedef-shapefunctiongradmatrixtype)**  |
| typedef Eigen::Matrix< double, [rows](structmodel_1_1_trial_prod#variable-rows), 1 > | **[EvalMatrixType](structmodel_1_1_trial_prod#typedef-evalmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialProd](structmodel_1_1_trial_prod#function-trialprod)**(const T1 & x, const T2 & y) |
| | **[TrialProd](structmodel_1_1_trial_prod#function-trialprod)**(T1 && x, const T2 & y) |
| | **[TrialProd](structmodel_1_1_trial_prod#function-trialprod)**(const T1 & x, T2 && y) |
| | **[TrialProd](structmodel_1_1_trial_prod#function-trialprod)**(T1 && x, T2 && y) |
| [ShapeFunctionMatrixType](structmodel_1_1_trial_prod#typedef-shapefunctionmatrixtype) | **[sfm](structmodel_1_1_trial_prod#function-sfm)**(const [ElementType](structmodel_1_1_trial_prod#typedef-elementtype) & ele, const [BaryType](structmodel_1_1_trial_prod#typedef-barytype) & bary) const |
| [ShapeFunctionGradMatrixType](structmodel_1_1_trial_prod#typedef-shapefunctiongradmatrixtype) | **[sfmGrad](structmodel_1_1_trial_prod#function-sfmgrad)**(const [ElementType](structmodel_1_1_trial_prod#typedef-elementtype) & ele, const [BaryType](structmodel_1_1_trial_prod#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_trial_prod#variable-dim)**  |
| constexpr static int | **[dofPerElement](structmodel_1_1_trial_prod#variable-dofperelement)**  |
| constexpr static int | **[rows](structmodel_1_1_trial_prod#variable-rows)**  |
| constexpr static int | **[cols](structmodel_1_1_trial_prod#variable-cols)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< T1 > | **[op1](structmodel_1_1_trial_prod#variable-op1)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< T2 > | **[op2](structmodel_1_1_trial_prod#variable-op2)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialProd< T1, T2 > >](structmodel_1_1_trial_expression_base)**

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
template <typename T1 ,
typename T2 >
struct model::TrialProd;
```

## Public Types Documentation

### typedef TrialFunctionType

```cpp
typedef T2::TrialFunctionType model::TrialProd< T1, T2 >::TrialFunctionType;
```


### typedef TrialBaseType

```cpp
typedef TrialBase<TrialFunctionType> model::TrialProd< T1, T2 >::TrialBaseType;
```


### typedef ElementType

```cpp
typedef TypeTraits<TrialFunctionType>::ElementType model::TrialProd< T1, T2 >::ElementType;
```


### typedef BaryType

```cpp
typedef TypeTraits<TrialFunctionType>::BaryType model::TrialProd< T1, T2 >::BaryType;
```


### typedef ShapeFunctionMatrixType

```cpp
typedef Eigen::Matrix<double,rows,dofPerElement> model::TrialProd< T1, T2 >::ShapeFunctionMatrixType;
```


### typedef ShapeFunctionGradMatrixType

```cpp
typedef Eigen::Matrix<double,rows*dim,dofPerElement> model::TrialProd< T1, T2 >::ShapeFunctionGradMatrixType;
```


### typedef EvalMatrixType

```cpp
typedef Eigen::Matrix<double,rows,1> model::TrialProd< T1, T2 >::EvalMatrixType;
```


## Public Functions Documentation

### function TrialProd

```cpp
inline TrialProd(
    const T1 & x,
    const T2 & y
)
```


### function TrialProd

```cpp
inline TrialProd(
    T1 && x,
    const T2 & y
)
```


### function TrialProd

```cpp
inline TrialProd(
    const T1 & x,
    T2 && y
)
```


### function TrialProd

```cpp
inline TrialProd(
    T1 && x,
    T2 && y
)
```


### function sfm

```cpp
inline ShapeFunctionMatrixType sfm(
    const ElementType & ele,
    const BaryType & bary
) const
```


### function sfmGrad

```cpp
inline ShapeFunctionGradMatrixType sfmGrad(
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
static constexpr static int rows =TrialProdRows<T1::rows,T1::cols,T2::rows>::rows;
```


### variable cols

```cpp
static constexpr static int cols =T2::cols;
```


### variable op1

```cpp
ExpressionRef< T1 > op1;
```


### variable op2

```cpp
ExpressionRef< T2 > op2;
```


-------------------------------

Updated on 2026-08-28 at 17:55:27 +0000
