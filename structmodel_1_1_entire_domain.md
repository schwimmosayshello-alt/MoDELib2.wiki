---
title: model::EntireDomain

---

# model::EntireDomain






`#include <EntireDomain.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType ,int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](Classes/structmodel_1_1_integration_domain.md)< FiniteElementType, 0, qOrder, QuadratureRule > | **[domain](Classes/structmodel_1_1_entire_domain.md#function-domain)**(const FiniteElementType & fe) |

## Public Functions Documentation

### function domain

```cpp
template <typename FiniteElementType ,
int qOrder,
template< short unsigned int, size_t > class QuadratureRule>
static inline IntegrationDomain< FiniteElementType, 0, qOrder, QuadratureRule > domain(
    const FiniteElementType & fe
)
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000