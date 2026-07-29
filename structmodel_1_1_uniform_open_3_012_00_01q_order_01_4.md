---

![Diagram](images/structmodel_1_1_uniform_open_3_012_00_01q_order_01_4__coll__graph.jpg)
title: model::UniformOpen< 2, qOrder >
summary: UniformOpen<2,N> places quadrature points at the barycenter N^2 self-similar subdivisions of the unit triangle. 

---

# model::UniformOpen< 2, qOrder >



UniformOpen<2,N> places quadrature points at the barycenter N^2 self-similar subdivisions of the unit triangle.  [More...](#detailed-description)


`#include <UniformOpen.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, 3, qOrder > | **[abcsissasAndWeights](structmodel_1_1_uniform_open_3_012_00_01q_order_01_4#function-abcsissasandweights)**() |

## Detailed Description

```cpp
template <size_t qOrder>
struct model::UniformOpen< 2, qOrder >;
```

UniformOpen<2,N> places quadrature points at the barycenter N^2 self-similar subdivisions of the unit triangle. 
## Public Functions Documentation

### function abcsissasAndWeights

```cpp
static inline Eigen::Matrix< double, 3, qOrder > abcsissasAndWeights()
```


-------------------------------

Updated on 2026-07-29 at 15:56:19 +0000
