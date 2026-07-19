---
title: model::StarsAndBars< N, k, k >

---

# model::StarsAndBars< N, k, k >



 [More...](#detailed-description)


`#include <StarsAndBars.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< int, [r](Classes/structmodel_1_1_stars_and_bars_3_01_n_00_01k_00_01k_01_4.md#variable-r), [N](Files/test_straight_exp_8m.md#variable-n) > | **[sAb](Classes/structmodel_1_1_stars_and_bars_3_01_n_00_01k_00_01k_01_4.md#function-sab)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[r](Classes/structmodel_1_1_stars_and_bars_3_01_n_00_01k_00_01k_01_4.md#variable-r)**  |

## Detailed Description

```cpp
template <int N,
int k>
struct model::StarsAndBars< N, k, k >;
```

## Public Functions Documentation

### function sAb

```cpp
static inline Eigen::Matrix< int, r, N > sAb()
```


## Public Attributes Documentation

### variable r

```cpp
static constexpr int r =CombinationWithRepetition<N-1,k-k>::value;
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000