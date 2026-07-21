---
title: model::StarsAndBars< N, 0, 0 >

---

# model::StarsAndBars< N, 0, 0 >



 [More...](#detailed-description)


`#include <StarsAndBars.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< int, [r](Classes/structmodel_1_1_stars_and_bars_3_01_n_00_010_00_010_01_4.md#variable-r), [N](Files/test_straight_exp_8m.md#variable-n) > | **[sAb](Classes/structmodel_1_1_stars_and_bars_3_01_n_00_010_00_010_01_4.md#function-sab)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[r](Classes/structmodel_1_1_stars_and_bars_3_01_n_00_010_00_010_01_4.md#variable-r)**  |

## Detailed Description

```cpp
template <int N>
struct model::StarsAndBars< N, 0, 0 >;
```

## Public Functions Documentation

### function sAb

```cpp
static inline Eigen::Matrix< int, r, N > sAb()
```


## Public Attributes Documentation

### variable r

```cpp
static constexpr int r =CombinationWithRepetition<N,0>::value;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000