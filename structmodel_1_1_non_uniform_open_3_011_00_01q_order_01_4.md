---
title: model::NonUniformOpen< 1, qOrder >
summary: NonUniformOpen<1,N> places quadrature points at the segments such that their density is high near the end points low away from the end points. 

---

# model::NonUniformOpen< 1, qOrder >



NonUniformOpen<1,N> places quadrature points at the segments such that their density is high near the end points low away from the end points.  [More...](#detailed-description)


`#include <NonUniformOpen.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, 2, qOrder > | **[abcsissasAndWeights](Classes/structmodel_1_1_non_uniform_open_3_011_00_01q_order_01_4.md#function-abcsissasandweights)**() |

## Detailed Description

```cpp
template <size_t qOrder>
struct model::NonUniformOpen< 1, qOrder >;
```

NonUniformOpen<1,N> places quadrature points at the segments such that their density is high near the end points low away from the end points. 
## Public Functions Documentation

### function abcsissasAndWeights

```cpp
static inline Eigen::Matrix< double, 2, qOrder > abcsissasAndWeights()
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000