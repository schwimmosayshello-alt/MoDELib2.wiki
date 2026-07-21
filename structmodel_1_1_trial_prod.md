---
title: model::TrialProd

---

# model::TrialProd



 [More...](#detailed-description)


`#include <TrialProd.h>`

Inherits from [model::TrialExpressionBase< TrialProd< T1, T2 > >](Classes/structmodel_1_1_trial_expression_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef T2::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_trial_prod.md#typedef-trialfunctiontype)**  |
| typedef [TrialBase](Classes/classmodel_1_1_trial_base.md)< [TrialFunctionType](Classes/structmodel_1_1_trial_prod.md#typedef-trialfunctiontype) > | **[TrialBaseType](Classes/structmodel_1_1_trial_prod.md#typedef-trialbasetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_trial_prod.md#typedef-trialfunctiontype) >::[ElementType](Classes/structmodel_1_1_trial_prod.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_trial_prod.md#typedef-elementtype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_trial_prod.md#typedef-trialfunctiontype) >::[BaryType](Classes/structmodel_1_1_trial_prod.md#typedef-barytype) | **[BaryType](Classes/structmodel_1_1_trial_prod.md#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [rows](Classes/structmodel_1_1_trial_prod.md#variable-rows), [dofPerElement](Classes/structmodel_1_1_trial_prod.md#variable-dofperelement) > | **[ShapeFunctionMatrixType](Classes/structmodel_1_1_trial_prod.md#typedef-shapefunctionmatrixtype)**  |
| typedef Eigen::Matrix< double, [rows](Classes/structmodel_1_1_trial_prod.md#variable-rows) *[dim](Classes/structmodel_1_1_trial_prod.md#variable-dim), [dofPerElement](Classes/structmodel_1_1_trial_prod.md#variable-dofperelement) > | **[ShapeFunctionGradMatrixType](Classes/structmodel_1_1_trial_prod.md#typedef-shapefunctiongradmatrixtype)**  |
| typedef Eigen::Matrix< double, [rows](Classes/structmodel_1_1_trial_prod.md#variable-rows), 1 > | **[EvalMatrixType](Classes/structmodel_1_1_trial_prod.md#typedef-evalmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TrialProd](Classes/structmodel_1_1_trial_prod.md#function-trialprod)**(const T1 & x, const T2 & y) |
| | **[TrialProd](Classes/structmodel_1_1_trial_prod.md#function-trialprod)**(T1 && x, const T2 & y) |
| | **[TrialProd](Classes/structmodel_1_1_trial_prod.md#function-trialprod)**(const T1 & x, T2 && y) |
| | **[TrialProd](Classes/structmodel_1_1_trial_prod.md#function-trialprod)**(T1 && x, T2 && y) |
| [ShapeFunctionMatrixType](Classes/structmodel_1_1_trial_prod.md#typedef-shapefunctionmatrixtype) | **[sfm](Classes/structmodel_1_1_trial_prod.md#function-sfm)**(const [ElementType](Classes/structmodel_1_1_trial_prod.md#typedef-elementtype) & ele, const [BaryType](Classes/structmodel_1_1_trial_prod.md#typedef-barytype) & bary) const |
| [ShapeFunctionGradMatrixType](Classes/structmodel_1_1_trial_prod.md#typedef-shapefunctiongradmatrixtype) | **[sfmGrad](Classes/structmodel_1_1_trial_prod.md#function-sfmgrad)**(const [ElementType](Classes/structmodel_1_1_trial_prod.md#typedef-elementtype) & ele, const [BaryType](Classes/structmodel_1_1_trial_prod.md#typedef-barytype) & bary) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_trial_prod.md#variable-dim)**  |
| constexpr static int | **[dofPerElement](Classes/structmodel_1_1_trial_prod.md#variable-dofperelement)**  |
| constexpr static int | **[rows](Classes/structmodel_1_1_trial_prod.md#variable-rows)**  |
| constexpr static int | **[cols](Classes/structmodel_1_1_trial_prod.md#variable-cols)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< T1 > | **[op1](Classes/structmodel_1_1_trial_prod.md#variable-op1)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< T2 > | **[op2](Classes/structmodel_1_1_trial_prod.md#variable-op2)**  |

## Additional inherited members

**Public Functions inherited from [model::TrialExpressionBase< TrialProd< T1, T2 > >](Classes/structmodel_1_1_trial_expression_base.md)**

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

Updated on 2026-07-21 at 19:07:54 +0000