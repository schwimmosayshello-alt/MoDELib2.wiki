---

![Diagram](images/structmodel_1_1_combination_without_repetition__coll__graph.jpg)
title: model::CombinationWithoutRepetition

---

# model::CombinationWithoutRepetition



 [More...](#detailed-description)


`#include <CombinationWithoutRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](structmodel_1_1_combination_without_repetition#variable-value), [k](triangle_8cpp#variable-k) > | **[combine](structmodel_1_1_combination_without_repetition#function-combine)**(const Eigen::Matrix< T, 1, [N](test_straight_exp_8m#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[value](structmodel_1_1_combination_without_repetition#variable-value)**  |

## Detailed Description

```cpp
template <int N,
int k>
struct model::CombinationWithoutRepetition;
```


Class template that computes [C(N,k)](class_c), the combination without repetition of k values taken from a pool of N values.

[C(N,k)](class_c) represents the number of ways to form un-ordered sets of k objects taken from a pool of N objects if repetition is not allowed. 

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

Updated on 2026-07-29 at 15:38:56 +0000
