---

![Diagram](images/structmodel_1_1_combination_with_repetition__coll__graph.jpg)
title: model::CombinationWithRepetition

---

# model::CombinationWithRepetition



 [More...](#detailed-description)


`#include <CombinationWithRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](structmodel_1_1_combination_with_repetition#variable-value), [k](structmodel_1_1_combination_with_repetition#variable-k) > | **[combine](structmodel_1_1_combination_with_repetition#function-combine)**(const Eigen::Matrix< T, 1, [N](structmodel_1_1_combination_with_repetition#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[N](structmodel_1_1_combination_with_repetition#variable-n)**  |
| constexpr int | **[k](structmodel_1_1_combination_with_repetition#variable-k)**  |
| constexpr int | **[value](structmodel_1_1_combination_with_repetition#variable-value)**  |

## Detailed Description

```cpp
template <int _N,
int _k>
struct model::CombinationWithRepetition;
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

Updated on 2026-07-29 at 15:38:56 +0000
