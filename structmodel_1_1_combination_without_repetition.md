---
title: model::CombinationWithoutRepetition

---

# model::CombinationWithoutRepetition



 [More...](#detailed-description)


`#include <CombinationWithoutRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](Classes/structmodel_1_1_combination_without_repetition.md#variable-value), [k](Files/triangle_8cpp.md#variable-k) > | **[combine](Classes/structmodel_1_1_combination_without_repetition.md#function-combine)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[value](Classes/structmodel_1_1_combination_without_repetition.md#variable-value)**  |

## Detailed Description

```cpp
template <int N,
int k>
struct model::CombinationWithoutRepetition;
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

### variable value

```cpp
static constexpr int value =Binomial<N,k>::value;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000