---
title: model::ExternalBoundary

---

# model::ExternalBoundary






`#include <ExternalBoundary.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType ,int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](Classes/structmodel_1_1_integration_domain.md)< FiniteElementType, 1, qOrder, QuadratureRule > | **[boundary](Classes/structmodel_1_1_external_boundary.md#function-boundary)**(const FiniteElementType & fe) |

## Public Functions Documentation

### function boundary

```cpp
template <typename FiniteElementType ,
int qOrder,
template< short unsigned int, size_t > class QuadratureRule>
static inline IntegrationDomain< FiniteElementType, 1, qOrder, QuadratureRule > boundary(
    const FiniteElementType & fe
)
```


-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000