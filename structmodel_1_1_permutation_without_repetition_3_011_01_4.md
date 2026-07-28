---
title: model::PermutationWithoutRepetition< 1 >

---

# model::PermutationWithoutRepetition< 1 >






`#include <PermutationWithoutRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[value](Classes/structmodel_1_1_permutation_without_repetition_3_011_01_4.md#function-value)**(int N) |
| template <typename T ,int N\> <br>const Eigen::Matrix< T, [k](Classes/structmodel_1_1_permutation_without_repetition_3_011_01_4.md#variable-k), [value](Classes/structmodel_1_1_permutation_without_repetition_3_011_01_4.md#function-value)([N](Files/test_straight_exp_8m.md#variable-n))> & | **[permute](Classes/structmodel_1_1_permutation_without_repetition_3_011_01_4.md#function-permute)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & pool) |
| template <typename T ,int N\> <br>const Eigen::Matrix< T, [k](Classes/structmodel_1_1_permutation_without_repetition_3_011_01_4.md#variable-k), 2 *[N](Files/test_straight_exp_8m.md#variable-n) > | **[permuteWithPlusMinusSign](Classes/structmodel_1_1_permutation_without_repetition_3_011_01_4.md#function-permutewithplusminussign)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[k](Classes/structmodel_1_1_permutation_without_repetition_3_011_01_4.md#variable-k)**  |

## Public Functions Documentation

### function value

```cpp
static inline constexpr int value(
    int N
)
```


### function permute

```cpp
template <typename T ,
int N>
static inline const Eigen::Matrix< T, k, value(N)> & permute(
    const Eigen::Matrix< T, 1, N > & pool
)
```


### function permuteWithPlusMinusSign

```cpp
template <typename T ,
int N>
static inline const Eigen::Matrix< T, k, 2 *N > permuteWithPlusMinusSign(
    const Eigen::Matrix< T, 1, N > & pool
)
```


## Public Attributes Documentation

### variable k

```cpp
static constexpr int k =1;
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000