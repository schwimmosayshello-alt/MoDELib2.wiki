---
title: model::CompareVectorsByComponent

---

# model::CompareVectorsByComponent



 [More...](#detailed-description)


`#include <CompareVectorsByComponent.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[operator()](Classes/structmodel_1_1_compare_vectors_by_component.md#function-operator())**(const Eigen::Matrix< T, [N](Files/test_straight_exp_8m.md#variable-n), 1 > & lhs, const Eigen::Matrix< T, [N](Files/test_straight_exp_8m.md#variable-n), 1 > & rhs) const |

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

Updated on 2026-07-23 at 17:34:06 +0000