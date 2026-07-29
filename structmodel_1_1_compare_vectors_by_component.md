---

![Diagram](images/structmodel_1_1_compare_vectors_by_component__coll__graph.jpg)
title: model::CompareVectorsByComponent

---

# model::CompareVectorsByComponent



 [More...](#detailed-description)


`#include <CompareVectorsByComponent.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[operator()](structmodel_1_1_compare_vectors_by_component#function-operator())**(const Eigen::Matrix< T, [N](test_straight_exp_8m#variable-n), 1 > & lhs, const Eigen::Matrix< T, [N](test_straight_exp_8m#variable-n), 1 > & rhs) const |

## Detailed Description

```cpp
template <typename T ,
unsigned int N,
typename PrecisionType  =T>
struct model::CompareVectorsByComponent;
```

## Public Functions Documentation

### function operator()

```cpp
inline bool operator()(
    const Eigen::Matrix< T, N, 1 > & lhs,
    const Eigen::Matrix< T, N, 1 > & rhs
) const
```


-------------------------------

Updated on 2026-07-29 at 15:56:19 +0000
