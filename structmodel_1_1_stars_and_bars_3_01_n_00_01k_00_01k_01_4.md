---

![Diagram](images/structmodel_1_1_stars_and_bars_3_01_n_00_01k_00_01k_01_4__coll__graph.jpg)
title: model::StarsAndBars< N, k, k >

---

# model::StarsAndBars< N, k, k >



 [More...](#detailed-description)


`#include <StarsAndBars.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< int, [r](structmodel_1_1_stars_and_bars_3_01_n_00_01k_00_01k_01_4#variable-r), [N](test_straight_exp_8m#variable-n) > | **[sAb](structmodel_1_1_stars_and_bars_3_01_n_00_01k_00_01k_01_4#function-sab)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[r](structmodel_1_1_stars_and_bars_3_01_n_00_01k_00_01k_01_4#variable-r)**  |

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

Updated on 2026-07-29 at 15:48:49 +0000
