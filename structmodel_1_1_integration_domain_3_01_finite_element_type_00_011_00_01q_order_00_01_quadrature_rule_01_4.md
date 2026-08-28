---

![Diagram](images/structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4__inherit__graph.jpg)
title: model::IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >

---

# model::IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule >



 [More...](#detailed-description)


`#include <IntegrationDomain.h>`

Inherits from std::deque< std::pair< const FiniteElementType::ElementType *const, int > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Quadrature](structmodel_1_1_quadrature)< [domainDim](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#variable-domaindim), qOrder, QuadratureRule > | **[QuadratureType](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#typedef-quadraturetype)**  |
| typedef [QuadratureType::VectorDim](structmodel_1_1_quadrature#typedef-vectordim) | **[AbscissaType](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#typedef-abscissatype)**  |
| typedef FiniteElementType::ElementType | **[ElementType](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#typedef-elementtype)**  |
| typedef [IntegrationDomain](structmodel_1_1_integration_domain)< FiniteElementType, 1, qOrder, QuadratureRule > | **[IntegrationDomainType](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#typedef-integrationdomaintype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const FiniteElementType::ElementType & | **[element](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#function-element)**(const size_t & k) const |
| template <typename AnyClass ,typename IntegrandType ,typename ... Args\> <br>void | **[integrate](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#function-integrate)**(const AnyClass *const C, IntegrandType & intgrl, IntegrandType(AnyClass::*)(const [AbscissaType](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#typedef-abscissatype) &, const [ElementType](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#typedef-elementtype) &, const int &, const Args &...) const mfp, const Args &... args) const |
| double | **[volume](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#function-volume)**() const |
| template <typename PointType \> <br>[IntegrationList](structmodel_1_1_integration_list)< [dimMinusDomainDim](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#variable-dimminusdomaindim), PointType > | **[integrationList](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#function-integrationlist)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#variable-dim)**  |
| constexpr static int | **[dimMinusDomainDim](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#variable-dimminusdomaindim)**  |
| constexpr static int | **[domainDim](structmodel_1_1_integration_domain_3_01_finite_element_type_00_011_00_01q_order_00_01_quadrature_rule_01_4#variable-domaindim)**  |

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

Updated on 2026-08-28 at 15:30:37 +0000
