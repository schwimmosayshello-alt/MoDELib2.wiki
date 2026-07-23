---
title: model::CombinationWithoutRepetition< k, k >

---

# model::CombinationWithoutRepetition< k, k >



 [More...](#detailed-description)


`#include <CombinationWithoutRepetition.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@9](Classes/structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4.md#enum-@9)** { N =k} |
| enum| **[@10](Classes/structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4.md#enum-@10)** { value =Binomial<N,k>::value} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](Classes/structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4.md#enumvalue-value), [k](Files/triangle_8cpp.md#variable-k) > | **[combine](Classes/structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4.md#function-combine)**(const Eigen::Matrix< T, 1, [N](Classes/structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4.md#enumvalue-n) > & pool) |

## Detailed Description

```cpp
template <int k>
struct model::CombinationWithoutRepetition< k, k >;
```

## Public Types Documentation

### enum @9

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| N | =k|   |




### enum @10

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

Updated on 2026-07-23 at 17:57:58 +0000