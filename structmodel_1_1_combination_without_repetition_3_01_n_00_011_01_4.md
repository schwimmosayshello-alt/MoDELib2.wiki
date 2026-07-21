---
title: model::CombinationWithoutRepetition< N, 1 >

---

# model::CombinationWithoutRepetition< N, 1 >



 [More...](#detailed-description)


`#include <CombinationWithoutRepetition.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@11](Classes/structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4.md#enum-@11)** { k =1} |
| enum| **[@12](Classes/structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4.md#enum-@12)** { value =Binomial<N,k>::value} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](Classes/structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4.md#enumvalue-value), [k](Classes/structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4.md#enumvalue-k) > | **[combine](Classes/structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4.md#function-combine)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & pool) |

## Detailed Description

```cpp
template <int N>
struct model::CombinationWithoutRepetition< N, 1 >;
```

## Public Types Documentation

### enum @11

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| k | =1|   |




### enum @12

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| value | =Binomial<N,k>::value|   |




## Public Functions Documentation

### function combine

```cpp
template <typename T >
static inline Eigen::Matrix< T, value, k > combine(
    const Eigen::Matrix< T, 1, N > & pool
)
```


poola row vector of N values


-------------------------------

Updated on 2026-07-21 at 18:47:52 +0000