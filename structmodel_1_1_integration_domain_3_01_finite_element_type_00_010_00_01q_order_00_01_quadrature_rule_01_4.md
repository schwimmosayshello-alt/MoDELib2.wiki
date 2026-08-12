---

![Diagram](images/structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4__inherit__graph.jpg)
title: model::IntegrationDomain< FiniteElementType, 0, qOrder, QuadratureRule >

---

# model::IntegrationDomain< FiniteElementType, 0, qOrder, QuadratureRule >



 [More...](#detailed-description)


`#include <IntegrationDomain.h>`

Inherits from std::deque< const FiniteElementType::ElementType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Quadrature](structmodel_1_1_quadrature)< [domainDim](structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4#variable-domaindim), qOrder, QuadratureRule > | **[QuadratureType](structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4#typedef-quadraturetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const FiniteElementType::ElementType & | **[element](structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4#function-element)**(const size_t & k) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4#variable-dim)**  |
| constexpr static int | **[domainDim](structmodel_1_1_integration_domain_3_01_finite_element_type_00_010_00_01q_order_00_01_quadrature_rule_01_4#variable-domaindim)**  |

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

Updated on 2026-08-12 at 15:47:53 +0000
