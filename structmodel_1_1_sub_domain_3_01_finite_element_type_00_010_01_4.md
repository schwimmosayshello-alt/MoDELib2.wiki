---
title: model::SubDomain< FiniteElementType, 0 >

---

# model::SubDomain< FiniteElementType, 0 >



 [More...](#detailed-description)


`#include <SubDomain.h>`

Inherits from std::deque< const FiniteElementType::ElementType * >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const FiniteElementType::ElementType & | **[element](Classes/structmodel_1_1_sub_domain_3_01_finite_element_type_00_010_01_4.md#function-element)**(const size_t & k) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_sub_domain_3_01_finite_element_type_00_010_01_4.md#variable-dim)**  |
| constexpr static int | **[domainDim](Classes/structmodel_1_1_sub_domain_3_01_finite_element_type_00_010_01_4.md#variable-domaindim)**  |

## Detailed Description

```cpp
template <typename FiniteElementType >
struct model::SubDomain< FiniteElementType, 0 >;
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

Updated on 2026-07-21 at 19:07:54 +0000