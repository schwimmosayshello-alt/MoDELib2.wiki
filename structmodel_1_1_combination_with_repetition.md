---
title: model::CombinationWithRepetition

---

# model::CombinationWithRepetition



 [More...](#detailed-description)


`#include <CombinationWithRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](Classes/structmodel_1_1_combination_with_repetition.md#variable-value), [k](Classes/structmodel_1_1_combination_with_repetition.md#variable-k) > | **[combine](Classes/structmodel_1_1_combination_with_repetition.md#function-combine)**(const Eigen::Matrix< T, 1, [N](Classes/structmodel_1_1_combination_with_repetition.md#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[N](Classes/structmodel_1_1_combination_with_repetition.md#variable-n)**  |
| constexpr int | **[k](Classes/structmodel_1_1_combination_with_repetition.md#variable-k)**  |
| constexpr int | **[value](Classes/structmodel_1_1_combination_with_repetition.md#variable-value)**  |

## Detailed Description

```cpp
template <int _N,
int _k>
struct model::CombinationWithRepetition;
```


Class template that computes [C(N,k)](Classes/class_c.md), the combination without repetition of k values taken from a pool of N values.

[C(N,k)](Classes/class_c.md) represents the number of ways to form un-ordered sets of k objects taken from a pool of N objects if repetition is not allowed. 

## Public Functions Documentation

### function combine

```cpp
template <typename T >
static inline Eigen::Matrix< T, value, k > combine(
    const Eigen::Matrix< T, 1, N > & pool
)
```


poola row vector of N values 

a matrix having in each row the


## Public Attributes Documentation

### variable N

```cpp
static constexpr int N =_N;
```


### variable k

```cpp
static constexpr int k =_k;
```


### variable value

```cpp
static constexpr int value =CTM::binomial(N+k-1,k);
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000