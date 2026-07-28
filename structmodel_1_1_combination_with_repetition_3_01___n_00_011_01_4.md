---
title: model::CombinationWithRepetition< _N, 1 >

---

# model::CombinationWithRepetition< _N, 1 >



 [More...](#detailed-description)


`#include <CombinationWithRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_011_01_4.md#variable-value), [k](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_011_01_4.md#variable-k) > | **[combine](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_011_01_4.md#function-combine)**(const Eigen::Matrix< T, 1, [N](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_011_01_4.md#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[N](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_011_01_4.md#variable-n)**  |
| constexpr int | **[k](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_011_01_4.md#variable-k)**  |
| constexpr int | **[value](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_011_01_4.md#variable-value)**  |

## Detailed Description

```cpp
template <int _N>
struct model::CombinationWithRepetition< _N, 1 >;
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
static constexpr int N =_N;
```


### variable k

```cpp
static constexpr int k =1;
```


### variable value

```cpp
static constexpr int value =CTM::binomial(N+k-1,k);
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000