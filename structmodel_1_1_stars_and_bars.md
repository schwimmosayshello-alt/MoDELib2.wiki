---
title: model::StarsAndBars

---

# model::StarsAndBars



 [More...](#detailed-description)


`#include <StarsAndBars.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< int, [r1](Classes/structmodel_1_1_stars_and_bars.md#variable-r1)+[r2](Classes/structmodel_1_1_stars_and_bars.md#variable-r2), [N](Files/test_straight_exp_8m.md#variable-n) > | **[sAb](Classes/structmodel_1_1_stars_and_bars.md#function-sab)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[r1](Classes/structmodel_1_1_stars_and_bars.md#variable-r1)**  |
| constexpr int | **[r2](Classes/structmodel_1_1_stars_and_bars.md#variable-r2)**  |

## Detailed Description

```cpp
template <int N,
int k,
int j =0>
struct model::StarsAndBars;
```


Class template that computes the possible sets of N integers whose sum is a given integer k. This is the solution of the Diophantine equation \(x_1+\ldots + x_N=k\). 

## Public Functions Documentation

### function sAb

```cpp
static inline Eigen::Matrix< int, r1+r2, N > sAb()
```


poola row vector of N values 

a matrix having in each row one of the combinatins of integers whose sum is k


## Public Attributes Documentation

### variable r1

```cpp
static constexpr int r1 =CombinationWithRepetition<N,k-j-1>::value;
```


### variable r2

```cpp
static constexpr int r2 =CombinationWithRepetition<N-1,k-j>::value;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000