---

![Diagram](images/structmodel_1_1_uniform_open_3_011_00_01q_order_01_4__coll__graph.jpg)
title: model::UniformOpen< 1, qOrder >
summary: UniformOpen<1,N> places quadrature points at the barycenter of equal subdivisions of size 1/N of the unit interval, that is q_i = 0.5/N + i/N (1=0...N-1) 

---

# model::UniformOpen< 1, qOrder >



UniformOpen<1,N> places quadrature points at the barycenter of equal subdivisions of size 1/N of the unit interval, that is q_i = 0.5/N + i/N (1=0...N-1)  [More...](#detailed-description)


`#include <UniformOpen.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, 2, qOrder > | **[abcsissasAndWeights](structmodel_1_1_uniform_open_3_011_00_01q_order_01_4#function-abcsissasandweights)**() |

## Detailed Description

```cpp
template <size_t qOrder>
struct model::UniformOpen< 1, qOrder >;
```

UniformOpen<1,N> places quadrature points at the barycenter of equal subdivisions of size 1/N of the unit interval, that is q_i = 0.5/N + i/N (1=0...N-1) 
## Public Functions Documentation

### function abcsissasAndWeights

```cpp
static inline Eigen::Matrix< double, 2, qOrder > abcsissasAndWeights()
```


-------------------------------

Updated on 2026-07-29 at 15:56:19 +0000
