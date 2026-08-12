---

![Diagram](images/structmodel_1_1_bilinear_weak_form__inherit__graph.jpg)
title: model::BilinearWeakForm

---

# model::BilinearWeakForm



 [More...](#detailed-description)


`#include <BilinearWeakForm.h>`

Inherits from [model::BilinearWeakExpression< BilinearWeakForm< _BilinearFormType, _IntegrationDomainType > >](structmodel_1_1_bilinear_weak_expression)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _BilinearFormType | **[BilinearFormType](structmodel_1_1_bilinear_weak_form#typedef-bilinearformtype)**  |
| typedef _IntegrationDomainType | **[IntegrationDomainType](structmodel_1_1_bilinear_weak_form#typedef-integrationdomaintype)**  |
| typedef [BilinearWeakForm](structmodel_1_1_bilinear_weak_form)< [BilinearFormType](structmodel_1_1_bilinear_weak_form#typedef-bilinearformtype), [IntegrationDomainType](structmodel_1_1_bilinear_weak_form#typedef-integrationdomaintype) > | **[BilinearWeakFormType](structmodel_1_1_bilinear_weak_form#typedef-bilinearweakformtype)**  |
| typedef BilinearFormType::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_bilinear_weak_form#typedef-trialfunctiontype)**  |
| typedef BilinearFormType::TestExpressionType | **[TestExpressionType](structmodel_1_1_bilinear_weak_form#typedef-testexpressiontype)**  |
| typedef BilinearFormType::TrialExpressionType | **[TrialExpressionType](structmodel_1_1_bilinear_weak_form#typedef-trialexpressiontype)**  |
| typedef TrialFunctionType::ElementType | **[ElementType](structmodel_1_1_bilinear_weak_form#typedef-elementtype)**  |
| typedef IntegrationDomainType::QuadratureType | **[QuadratureType](structmodel_1_1_bilinear_weak_form#typedef-quadraturetype)**  |
| typedef [QuadratureType::VectorDim](py_mo_d_e_lib_8cxx#typedef-vectordim) | **[AbscissaType](structmodel_1_1_bilinear_weak_form#typedef-abscissatype)**  |
| typedef Eigen::Matrix< double, [dofPerElement](structmodel_1_1_bilinear_weak_form#variable-dofperelement), [dofPerElement](structmodel_1_1_bilinear_weak_form#variable-dofperelement) > | **[ElementMatrixType](structmodel_1_1_bilinear_weak_form#typedef-elementmatrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BilinearWeakForm](structmodel_1_1_bilinear_weak_form#function-bilinearweakform)**(const [BilinearFormType](structmodel_1_1_bilinear_weak_form#typedef-bilinearformtype) & bf, const [IntegrationDomainType](structmodel_1_1_bilinear_weak_form#typedef-integrationdomaintype) & dom) |
| | **[BilinearWeakForm](structmodel_1_1_bilinear_weak_form#function-bilinearweakform)**([BilinearFormType](structmodel_1_1_bilinear_weak_form#typedef-bilinearformtype) && bf, const [IntegrationDomainType](structmodel_1_1_bilinear_weak_form#typedef-integrationdomaintype) & dom) |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Triplet< double > > | **[globalTriplets](structmodel_1_1_bilinear_weak_form#function-globaltriplets)**() const |
| template <typename AbscissaType \> <br>[ElementMatrixType](structmodel_1_1_bilinear_weak_form#typedef-elementmatrixtype) | **[elementAssemblyKernel](structmodel_1_1_bilinear_weak_form#function-elementassemblykernel)**(const [AbscissaType](structmodel_1_1_bilinear_weak_form#typedef-abscissatype) & a, const [ElementType](structmodel_1_1_bilinear_weak_form#typedef-elementtype) & ele) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_bilinear_weak_form#variable-dim)**  |
| constexpr static int | **[nodesPerElement](structmodel_1_1_bilinear_weak_form#variable-nodesperelement)**  |
| constexpr static int | **[dofPerNode](structmodel_1_1_bilinear_weak_form#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](structmodel_1_1_bilinear_weak_form#variable-dofperelement)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< [BilinearFormType](structmodel_1_1_bilinear_weak_form#typedef-bilinearformtype) > | **[bilinearForm](structmodel_1_1_bilinear_weak_form#variable-bilinearform)**  |
| const [IntegrationDomainType](structmodel_1_1_bilinear_weak_form#typedef-integrationdomaintype) & | **[domain](structmodel_1_1_bilinear_weak_form#variable-domain)**  |

## Additional inherited members

**Public Functions inherited from [model::BilinearWeakExpression< BilinearWeakForm< _BilinearFormType, _IntegrationDomainType > >](structmodel_1_1_bilinear_weak_expression)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_bilinear_weak_expression#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_bilinear_weak_expression#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_bilinear_weak_expression#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_bilinear_weak_expression#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_bilinear_weak_expression#function-operator-const-derived-&)**() const |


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

Updated on 2026-08-12 at 15:59:17 +0000
