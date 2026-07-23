---
title: model::IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >

---

# model::IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >



 [More...](#detailed-description)


`#include <IntegrationDomain.h>`

Inherits from std::deque< std::pair< const FiniteElementType::ElementType *const, int > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Quadrature](Classes/structmodel_1_1_quadrature.md)< [domainDim](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#variable-domaindim), qOrder, QuadratureRule > | **[QuadratureType](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#typedef-quadraturetype)**  |
| typedef [QuadratureType::VectorDim](Classes/structmodel_1_1_quadrature.md#typedef-vectordim) | **[AbscissaType](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#typedef-abscissatype)**  |
| typedef FiniteElementType::ElementType | **[ElementType](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#typedef-elementtype)**  |
| typedef [IntegrationDomain](Classes/structmodel_1_1_integration_domain.md)< FiniteElementType, 1, qOrder, QuadratureRule > | **[IntegrationDomainType](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#typedef-integrationdomaintype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const FiniteElementType::ElementType & | **[element](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#function-element)**(const size_t & k) const |
| template <typename AnyClass ,typename IntegrandType ,typename ... Args\> <br>void | **[integrate](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#function-integrate)**(const AnyClass *const C, IntegrandType & intgrl, IntegrandType(AnyClass::*)(const [AbscissaType](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#typedef-abscissatype) &, const [ElementType](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#typedef-elementtype) &, const int &, const Args &...) const mfp, const Args &... args) const |
| double | **[volume](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#function-volume)**() const |
| template <typename PointType \> <br>[IntegrationList](Classes/structmodel_1_1_integration_list.md)< [dimMinusDomainDim](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#variable-dimminusdomaindim), PointType > | **[integrationList](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#function-integrationlist)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#variable-dim)**  |
| constexpr static int | **[dimMinusDomainDim](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#variable-dimminusdomaindim)**  |
| constexpr static int | **[domainDim](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4.md#variable-domaindim)**  |

## Detailed Description

```cpp
template <typename FiniteElementType ,
int qOrder,
template< short unsigned int, size_t > class QuadratureRule>
struct model::IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >;
```

## Public Types Documentation

### typedef QuadratureType

```cpp
typedef Quadrature<domainDim,qOrder,QuadratureRule> model::IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >::QuadratureType;
```


### typedef AbscissaType

```cpp
typedef QuadratureType::VectorDim model::IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >::AbscissaType;
```


### typedef ElementType

```cpp
typedef FiniteElementType::ElementType model::IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >::ElementType;
```


### typedef IntegrationDomainType

```cpp
typedef IntegrationDomain<FiniteElementType,1,qOrder,QuadratureRule> model::IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >::IntegrationDomainType;
```


## Public Functions Documentation

### function element

```cpp
inline const FiniteElementType::ElementType & element(
    const size_t & k
) const
```


### function integrate

```cpp
template <typename AnyClass ,
typename IntegrandType ,
typename ... Args>
inline void integrate(
    const AnyClass *const C,
    IntegrandType & intgrl,
    IntegrandType(AnyClass::*)(const AbscissaType &, const ElementType &, const int &, const Args &...) const mfp,
    const Args &... args
) const
```


### function volume

```cpp
inline double volume() const
```


### function integrationList

```cpp
template <typename PointType >
inline IntegrationList< dimMinusDomainDim, PointType > integrationList() const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =FiniteElementType::dim;
```


### variable dimMinusDomainDim

```cpp
static constexpr static int dimMinusDomainDim =1;
```


### variable domainDim

```cpp
static constexpr static int domainDim =dim-dimMinusDomainDim;
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000