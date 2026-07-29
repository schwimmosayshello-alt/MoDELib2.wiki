---

![Diagram](images/structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4__coll__graph.jpg)
title: model::CombinationWithoutRepetition< k, k >

---

# model::CombinationWithoutRepetition< k, k >



 [More...](#detailed-description)


`#include <CombinationWithoutRepetition.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@9](structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4#enum-@9)** { N =k} |
| enum| **[@10](structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4#enum-@10)** { value =Binomial<N,k>::value} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4#enumvalue-value), [k](triangle_8cpp#variable-k) > | **[combine](structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4#function-combine)**(const Eigen::Matrix< T, 1, [N](structmodel_1_1_combination_without_repetition_3_01k_00_01k_01_4#enumvalue-n) > & pool) |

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

Updated on 2026-07-29 at 15:48:49 +0000
