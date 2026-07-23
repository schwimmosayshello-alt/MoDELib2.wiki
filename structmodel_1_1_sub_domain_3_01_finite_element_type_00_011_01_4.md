---
title: model::SubDomain< FiniteElementType, 1 >

---

# model::SubDomain< FiniteElementType, 1 >



 [More...](#detailed-description)


`#include <SubDomain.h>`

Inherits from std::deque< std::pair< const FiniteElementType::ElementType *const, int > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SubDomain](Classes/structmodel_1_1_sub_domain.md)< FiniteElementType, 1 > | **[SubDomainType](Classes/structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4.md#typedef-subdomaintype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const FiniteElementType::ElementType & | **[element](Classes/structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4.md#function-element)**(const size_t & k) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4.md#variable-dim)**  |
| constexpr static int | **[dimMinusDomainDim](Classes/structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4.md#variable-dimminusdomaindim)**  |
| constexpr static int | **[domainDim](Classes/structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4.md#variable-domaindim)**  |

## Detailed Description

```cpp
template <typename FiniteElementType >
struct model::SubDomain< FiniteElementType, 1 >;
```

## Public Types Documentation

### typedef SubDomainType

```cpp
typedef SubDomain<FiniteElementType,1> model::SubDomain< FiniteElementType, 1 >::SubDomainType;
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


### variable dimMinusDomainDim

```cpp
static constexpr static int dimMinusDomainDim =1;
```


### variable domainDim

```cpp
static constexpr static int domainDim =dim-dimMinusDomainDim;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000