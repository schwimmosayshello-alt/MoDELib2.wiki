---

![Diagram](images/structmodel_1_1_combination_with_repetition_3_011_00_01k_01_4__coll__graph.jpg)
title: model::CombinationWithRepetition< 1, k >

---

# model::CombinationWithRepetition< 1, k >



 [More...](#detailed-description)


`#include <CombinationWithRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](structmodel_1_1_combination_with_repetition_3_011_00_01k_01_4#variable-value), [k](triangle_8cpp#variable-k) > | **[combine](structmodel_1_1_combination_with_repetition_3_011_00_01k_01_4#function-combine)**(const Eigen::Matrix< T, 1, [N](structmodel_1_1_combination_with_repetition_3_011_00_01k_01_4#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[N](structmodel_1_1_combination_with_repetition_3_011_00_01k_01_4#variable-n)**  |
| constexpr int | **[value](structmodel_1_1_combination_with_repetition_3_011_00_01k_01_4#variable-value)**  |

## Detailed Description

```cpp
template <int k>
struct model::CombinationWithRepetition< 1, k >;
```

## Public Functions Documentation

### function combine

```cpp
template <typename T >
static inline Eigen::Matrix< T, value, k > combine(
    const Eigen::Matrix< T, 1, N > & pool
)
```


poola row vector of N values


## Public Attributes Documentation

### variable N

```cpp
static constexpr int N =1;
```


### variable value

```cpp
static constexpr int value =CTM::binomial(N+k-1,k);
```


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
