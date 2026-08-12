---

![Diagram](images/structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4__inherit__graph.jpg)
title: model::SubDomain< FiniteElementType, 1 >

---

# model::SubDomain< FiniteElementType, 1 >



 [More...](#detailed-description)


`#include <SubDomain.h>`

Inherits from std::deque< std::pair< const FiniteElementType::ElementType *const, int > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SubDomain](structmodel_1_1_sub_domain)< FiniteElementType, 1 > | **[SubDomainType](structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4#typedef-subdomaintype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const FiniteElementType::ElementType & | **[element](structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4#function-element)**(const size_t & k) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4#variable-dim)**  |
| constexpr static int | **[dimMinusDomainDim](structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4#variable-dimminusdomaindim)**  |
| constexpr static int | **[domainDim](structmodel_1_1_sub_domain_3_01_finite_element_type_00_011_01_4#variable-domaindim)**  |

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

Updated on 2026-08-12 at 15:55:21 +0000
