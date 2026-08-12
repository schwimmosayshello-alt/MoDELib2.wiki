---
title: model::EntireDomain

---

# model::EntireDomain






`#include <EntireDomain.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType ,int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](structmodel_1_1_integration_domain)< FiniteElementType, 0, qOrder, QuadratureRule > | **[domain](structmodel_1_1_entire_domain#function-domain)**(const FiniteElementType & fe) |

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

Updated on 2026-08-12 at 16:21:11 +0000