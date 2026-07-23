---
title: model::LinearWeakForm

---

# model::LinearWeakForm



 [More...](#detailed-description)


`#include <LinearWeakForm.h>`

Inherits from [model::LinearWeakExpression< LinearWeakForm< _LinearFormType, _IntegrationDomainType > >](Classes/structmodel_1_1_linear_weak_expression.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _LinearFormType | **[LinearFormType](Classes/structmodel_1_1_linear_weak_form.md#typedef-linearformtype)**  |
| typedef _IntegrationDomainType | **[IntegrationDomainType](Classes/structmodel_1_1_linear_weak_form.md#typedef-integrationdomaintype)**  |
| typedef [LinearWeakForm](Classes/structmodel_1_1_linear_weak_form.md)< [LinearFormType](Classes/structmodel_1_1_linear_weak_form.md#typedef-linearformtype), [IntegrationDomainType](Classes/structmodel_1_1_linear_weak_form.md#typedef-integrationdomaintype) > | **[LinearWeakFormType](Classes/structmodel_1_1_linear_weak_form.md#typedef-linearweakformtype)**  |
| typedef LinearFormType::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_linear_weak_form.md#typedef-trialfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearWeakForm](Classes/structmodel_1_1_linear_weak_form.md#function-linearweakform)**(const [LinearFormType](Classes/structmodel_1_1_linear_weak_form.md#typedef-linearformtype) & lF, const [IntegrationDomainType](Classes/structmodel_1_1_linear_weak_form.md#typedef-integrationdomaintype) & dom) |
| | **[LinearWeakForm](Classes/structmodel_1_1_linear_weak_form.md#function-linearweakform)**([LinearFormType](Classes/structmodel_1_1_linear_weak_form.md#typedef-linearformtype) && lF, const [IntegrationDomainType](Classes/structmodel_1_1_linear_weak_form.md#typedef-integrationdomaintype) & dom) |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > | **[globalVector](Classes/structmodel_1_1_linear_weak_form.md#function-globalvector)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_linear_weak_form.md#variable-dim)**  |
| constexpr static int | **[domainDim](Classes/structmodel_1_1_linear_weak_form.md#variable-domaindim)**  |
| [ExpressionRef](Classes/classmodel_1_1_expression_ref.md)< [LinearFormType](Classes/structmodel_1_1_linear_weak_form.md#typedef-linearformtype) > | **[linearForm](Classes/structmodel_1_1_linear_weak_form.md#variable-linearform)**  |
| const [IntegrationDomainType](Classes/structmodel_1_1_linear_weak_form.md#typedef-integrationdomaintype) & | **[domain](Classes/structmodel_1_1_linear_weak_form.md#variable-domain)**  |

## Additional inherited members

**Public Functions inherited from [model::LinearWeakExpression< LinearWeakForm< _LinearFormType, _IntegrationDomainType > >](Classes/structmodel_1_1_linear_weak_expression.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_linear_weak_expression.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_linear_weak_expression.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_linear_weak_expression.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_linear_weak_expression.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_linear_weak_expression.md#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename _LinearFormType ,
typename _IntegrationDomainType >
struct model::LinearWeakForm;
```

## Public Types Documentation

### typedef LinearFormType

```cpp
typedef _LinearFormType model::LinearWeakForm< _LinearFormType, _IntegrationDomainType >::LinearFormType;
```


### typedef IntegrationDomainType

```cpp
typedef _IntegrationDomainType model::LinearWeakForm< _LinearFormType, _IntegrationDomainType >::IntegrationDomainType;
```


### typedef LinearWeakFormType

```cpp
typedef LinearWeakForm<LinearFormType,IntegrationDomainType> model::LinearWeakForm< _LinearFormType, _IntegrationDomainType >::LinearWeakFormType;
```


### typedef TrialFunctionType

```cpp
typedef LinearFormType::TrialFunctionType model::LinearWeakForm< _LinearFormType, _IntegrationDomainType >::TrialFunctionType;
```


## Public Functions Documentation

### function LinearWeakForm

```cpp
inline LinearWeakForm(
    const LinearFormType & lF,
    const IntegrationDomainType & dom
)
```


### function LinearWeakForm

```cpp
inline LinearWeakForm(
    LinearFormType && lF,
    const IntegrationDomainType & dom
)
```


### function globalVector

```cpp
inline Eigen::Matrix< double, Eigen::Dynamic, 1 > globalVector() const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =IntegrationDomainType::dim;
```


### variable domainDim

```cpp
static constexpr static int domainDim =IntegrationDomainType::domainDim;
```


### variable linearForm

```cpp
ExpressionRef< LinearFormType > linearForm;
```


### variable domain

```cpp
const IntegrationDomainType & domain;
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000