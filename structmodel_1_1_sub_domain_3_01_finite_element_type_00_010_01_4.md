---

![Diagram](images/structmodel_1_1_sub_domain_3_01_finite_element_type_00_010_01_4__inherit__graph.jpg)
title: model::SubDomain< FiniteElementType, 0 >

---

# model::SubDomain< FiniteElementType, 0 >



 [More...](#detailed-description)


`#include <SubDomain.h>`

Inherits from std::deque< const FiniteElementType::ElementType * >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const FiniteElementType::ElementType & | **[element](structmodel_1_1_sub_domain_3_01_finite_element_type_00_010_01_4#function-element)**(const size_t & k) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_sub_domain_3_01_finite_element_type_00_010_01_4#variable-dim)**  |
| constexpr static int | **[domainDim](structmodel_1_1_sub_domain_3_01_finite_element_type_00_010_01_4#variable-domaindim)**  |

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

Updated on 2026-08-12 at 15:59:17 +0000
