---

![Diagram](images/structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4__coll__graph.jpg)
title: model::CombinationWithoutRepetition< N, 1 >

---

# model::CombinationWithoutRepetition< N, 1 >



 [More...](#detailed-description)


`#include <CombinationWithoutRepetition.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@11](structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4#enum-@11)** { k =1} |
| enum| **[@12](structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4#enum-@12)** { value =Binomial<N,k>::value} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< T, [value](structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4#enumvalue-value), [k](structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4#enumvalue-k) > | **[combine](structmodel_1_1_combination_without_repetition_3_01_n_00_011_01_4#function-combine)**(const Eigen::Matrix< T, 1, [N](test_straight_exp_8m#variable-n) > & pool) |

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

Updated on 2026-07-29 at 15:53:54 +0000
