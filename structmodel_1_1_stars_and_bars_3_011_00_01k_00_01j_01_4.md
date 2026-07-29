---

![Diagram](images/structmodel_1_1_stars_and_bars_3_011_00_01k_00_01j_01_4__coll__graph.jpg)
title: model::StarsAndBars< 1, k, j >

---

# model::StarsAndBars< 1, k, j >



 [More...](#detailed-description)


`#include <StarsAndBars.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< int, [r](structmodel_1_1_stars_and_bars_3_011_00_01k_00_01j_01_4#variable-r), 1 > | **[sAb](structmodel_1_1_stars_and_bars_3_011_00_01k_00_01j_01_4#function-sab)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[r](structmodel_1_1_stars_and_bars_3_011_00_01k_00_01j_01_4#variable-r)**  |

## Detailed Description

```cpp
template <int k,
int j>
struct model::StarsAndBars< 1, k, j >;
```

## Public Functions Documentation

### function sAb

```cpp
static inline Eigen::Matrix< int, r, 1 > sAb()
```


## Public Attributes Documentation

### variable r

```cpp
static constexpr int r =CombinationWithRepetition<1,k-j>::value;
```


-------------------------------

Updated on 2026-07-29 at 15:56:19 +0000
