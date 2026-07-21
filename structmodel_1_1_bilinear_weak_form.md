---
title: model::BilinearWeakForm

---

# model::BilinearWeakForm



 [More...](#detailed-description)


`#include <BilinearWeakForm.h>`

Inherits from [model::BilinearWeakExpression< BilinearWeakForm< _BilinearFormType, _IntegrationDomainType > >](Classes/structmodel_1_1_bilinear_weak_expression.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _BilinearFormType | **[BilinearFormType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-bilinearformtype)**  |
| typedef _IntegrationDomainType | **[IntegrationDomainType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-integrationdomaintype)**  |
| typedef [BilinearWeakForm](Classes/structmodel_1_1_bilinear_weak_form.md)< [BilinearFormType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-bilinearformtype), [IntegrationDomainType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-integrationdomaintype) > | **[BilinearWeakFormType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-bilinearweakformtype)**  |
| typedef BilinearFormType::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-trialfunctiontype)**  |
| typedef BilinearFormType::TestExpressionType | **[TestExpressionType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-testexpressiontype)**  |
| typedef BilinearFormType::TrialExpressionType | **[TrialExpressionType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-trialexpressiontype)**  |
| typedef TrialFunctionType::ElementType | **[ElementType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-elementtype)**  |
| typedef IntegrationDomainType::QuadratureType | **[QuadratureType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-quadraturetype)**  |
| typedef [QuadratureType::VectorDim](Files/py_mo_d_e_lib_8cxx.md#typedef-vectordim) | **[AbscissaType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-abscissatype)**  |
| typedef Eigen::Matrix< double, [dofPerElement](Classes/structmodel_1_1_bilinear_weak_form.md#variable-dofperelement), [dofPerElement](Classes/structmodel_1_1_bilinear_weak_form.md#variable-dofperelement) > | **[ElementMatrixType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-elementmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BilinearWeakForm](Classes/structmodel_1_1_bilinear_weak_form.md#function-bilinearweakform)**(const [BilinearFormType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-bilinearformtype) & bf, const [IntegrationDomainType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-integrationdomaintype) & dom) |
| | **[BilinearWeakForm](Classes/structmodel_1_1_bilinear_weak_form.md#function-bilinearweakform)**([BilinearFormType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-bilinearformtype) && bf, const [IntegrationDomainType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-integrationdomaintype) & dom) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Triplet< double > > | **[globalTriplets](Classes/structmodel_1_1_bilinear_weak_form.md#function-globaltriplets)**() const |
| template <typename AbscissaType \> <br>[ElementMatrixType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-elementmatrixtype) | **[elementAssemblyKernel](Classes/structmodel_1_1_bilinear_weak_form.md#function-elementassemblykernel)**(const [AbscissaType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-abscissatype) & a, const [ElementType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-elementtype) & ele) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_bilinear_weak_form.md#variable-dim)**  |
| constexpr static int | **[nodesPerElement](Classes/structmodel_1_1_bilinear_weak_form.md#variable-nodesperelement)**  |
| constexpr static int | **[dofPerNode](Classes/structmodel_1_1_bilinear_weak_form.md#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](Classes/structmodel_1_1_bilinear_weak_form.md#variable-dofperelement)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< [BilinearFormType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-bilinearformtype) > | **[bilinearForm](Classes/structmodel_1_1_bilinear_weak_form.md#variable-bilinearform)**  |
| const [IntegrationDomainType](Classes/structmodel_1_1_bilinear_weak_form.md#typedef-integrationdomaintype) & | **[domain](Classes/structmodel_1_1_bilinear_weak_form.md#variable-domain)**  |

## Additional inherited members

**Public Functions inherited from [model::BilinearWeakExpression< BilinearWeakForm< _BilinearFormType, _IntegrationDomainType > >](Classes/structmodel_1_1_bilinear_weak_expression.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_bilinear_weak_expression.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_bilinear_weak_expression.md#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename _BilinearFormType ,
typename _IntegrationDomainType >
struct model::BilinearWeakForm;
```

## Public Types Documentation

### typedef BilinearFormType

```cpp
typedef _BilinearFormType model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::BilinearFormType;
```


### typedef IntegrationDomainType

```cpp
typedef _IntegrationDomainType model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::IntegrationDomainType;
```


### typedef BilinearWeakFormType

```cpp
typedef BilinearWeakForm<BilinearFormType,IntegrationDomainType> model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::BilinearWeakFormType;
```


### typedef TrialFunctionType

```cpp
typedef BilinearFormType::TrialFunctionType model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::TrialFunctionType;
```


### typedef TestExpressionType

```cpp
typedef BilinearFormType::TestExpressionType model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::TestExpressionType;
```


### typedef TrialExpressionType

```cpp
typedef BilinearFormType::TrialExpressionType model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::TrialExpressionType;
```


### typedef ElementType

```cpp
typedef TrialFunctionType::ElementType model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::ElementType;
```


### typedef QuadratureType

```cpp
typedef IntegrationDomainType::QuadratureType model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::QuadratureType;
```


### typedef AbscissaType

```cpp
typedef QuadratureType::VectorDim model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::AbscissaType;
```


### typedef ElementMatrixType

```cpp
typedef Eigen::Matrix<double,dofPerElement,dofPerElement> model::BilinearWeakForm< _BilinearFormType, _IntegrationDomainType >::ElementMatrixType;
```


## Public Functions Documentation

### function BilinearWeakForm

```cpp
inline BilinearWeakForm(
    const BilinearFormType & bf,
    const IntegrationDomainType & dom
)
```


### function BilinearWeakForm

```cpp
inline BilinearWeakForm(
    BilinearFormType && bf,
    const IntegrationDomainType & dom
)
```


### function globalTriplets

```cpp
inline std::vector< Eigen::Triplet< double > > globalTriplets() const
```


### function elementAssemblyKernel

```cpp
template <typename AbscissaType >
inline ElementMatrixType elementAssemblyKernel(
    const AbscissaType & a,
    const ElementType & ele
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


### variable bilinearForm

```cpp
ExpressionRef< BilinearFormType > bilinearForm;
```


### variable domain

```cpp
const IntegrationDomainType & domain;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000