---

![Diagram](images/structmodel_1_1_external_boundary__coll__graph.jpg)
title: model::ExternalBoundary

---

# model::ExternalBoundary






`#include <ExternalBoundary.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType ,int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>[IntegrationDomain](structmodel_1_1_integration_domain)< FiniteElementType, 1, qOrder, QuadratureRule > | **[boundary](structmodel_1_1_external_boundary#function-boundary)**(const FiniteElementType & fe) |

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

Updated on 2026-07-29 at 15:38:55 +0000
