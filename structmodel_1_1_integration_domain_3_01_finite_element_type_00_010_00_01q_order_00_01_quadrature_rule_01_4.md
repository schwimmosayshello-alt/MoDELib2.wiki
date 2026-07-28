---
title: model::IntegrationDomain< FiniteElementType, 0, qOrder, QuadratureRule >

---

# model::IntegrationDomain< FiniteElementType, 0, qOrder, QuadratureRule >



 [More...](#detailed-description)


`#include <IntegrationDomain.h>`

Inherits from std::deque< const FiniteElementType::ElementType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Quadrature](Classes/structmodel_1_1_quadrature.md)< [domainDim](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4.md#variable-domaindim), qOrder, QuadratureRule > | **[QuadratureType](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4.md#typedef-quadraturetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const FiniteElementType::ElementType & | **[element](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4.md#function-element)**(const size_t & k) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4.md#variable-dim)**  |
| constexpr static int | **[domainDim](Classes/structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4.md#variable-domaindim)**  |

## Detailed Description

```cpp
template <typename FiniteElementType ,
int qOrder,
template< short unsigned int, size_t > class QuadratureRule>
struct model::IntegrationDomain< FiniteElementType, 0, qOrder, QuadratureRule >;
```

## Public Types Documentation

### typedef QuadratureType

```cpp
typedef Quadrature<domainDim,qOrder,QuadratureRule> model::IntegrationDomain< FiniteElementType, 0, qOrder, QuadratureRule >::QuadratureType;
```


## Public Functions Documentation

### function element

```cpp
inline const FiniteElementType::ElementType & element(
    const size_t & k
) const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =FiniteElementType::dim;
```


### variable domainDim

```cpp
static constexpr static int domainDim =dim;
```


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000