---

![Diagram](images/structmodel_1_1_linear_weak_form__inherit__graph.jpg)
title: model::LinearWeakForm

---

# model::LinearWeakForm



 [More...](#detailed-description)


`#include <LinearWeakForm.h>`

Inherits from [model::LinearWeakExpression< LinearWeakForm< _LinearFormType, _IntegrationDomainType > >](structmodel_1_1_linear_weak_expression)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _LinearFormType | **[LinearFormType](structmodel_1_1_linear_weak_form#typedef-linearformtype)**  |
| typedef _IntegrationDomainType | **[IntegrationDomainType](structmodel_1_1_linear_weak_form#typedef-integrationdomaintype)**  |
| typedef [LinearWeakForm](structmodel_1_1_linear_weak_form)< [LinearFormType](structmodel_1_1_linear_weak_form#typedef-linearformtype), [IntegrationDomainType](structmodel_1_1_linear_weak_form#typedef-integrationdomaintype) > | **[LinearWeakFormType](structmodel_1_1_linear_weak_form#typedef-linearweakformtype)**  |
| typedef LinearFormType::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_linear_weak_form#typedef-trialfunctiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearWeakForm](structmodel_1_1_linear_weak_form#function-linearweakform)**(const [LinearFormType](structmodel_1_1_linear_weak_form#typedef-linearformtype) & lF, const [IntegrationDomainType](structmodel_1_1_linear_weak_form#typedef-integrationdomaintype) & dom) |
| | **[LinearWeakForm](structmodel_1_1_linear_weak_form#function-linearweakform)**([LinearFormType](structmodel_1_1_linear_weak_form#typedef-linearformtype) && lF, const [IntegrationDomainType](structmodel_1_1_linear_weak_form#typedef-integrationdomaintype) & dom) |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > | **[globalVector](structmodel_1_1_linear_weak_form#function-globalvector)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_linear_weak_form#variable-dim)**  |
| constexpr static int | **[domainDim](structmodel_1_1_linear_weak_form#variable-domaindim)**  |
| [ExpressionRef](classmodel_1_1_expression_ref)< [LinearFormType](structmodel_1_1_linear_weak_form#typedef-linearformtype) > | **[linearForm](structmodel_1_1_linear_weak_form#variable-linearform)**  |
| const [IntegrationDomainType](structmodel_1_1_linear_weak_form#typedef-integrationdomaintype) & | **[domain](structmodel_1_1_linear_weak_form#variable-domain)**  |

## Additional inherited members

**Public Functions inherited from [model::LinearWeakExpression< LinearWeakForm< _LinearFormType, _IntegrationDomainType > >](structmodel_1_1_linear_weak_expression)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_linear_weak_expression#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_linear_weak_expression#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_linear_weak_expression#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_linear_weak_expression#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_linear_weak_expression#function-operator-const-derived-&)**() const |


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

Updated on 2026-08-28 at 17:54:00 +0000
