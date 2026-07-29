---

![Diagram](images/structmodel_1_1_permutation_without_repetition_3_011_01_4__coll__graph.jpg)
title: model::PermutationWithoutRepetition< 1 >

---

# model::PermutationWithoutRepetition< 1 >






`#include <PermutationWithoutRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[value](structmodel_1_1_permutation_without_repetition_3_011_01_4#function-value)**(int N) |
| template <typename T ,int N\> <br>const Eigen::Matrix< T, [k](structmodel_1_1_permutation_without_repetition_3_011_01_4#variable-k), [value](structmodel_1_1_permutation_without_repetition_3_011_01_4#function-value)([N](test_straight_exp_8m#variable-n))> & | **[permute](structmodel_1_1_permutation_without_repetition_3_011_01_4#function-permute)**(const Eigen::Matrix< T, 1, [N](test_straight_exp_8m#variable-n) > & pool) |
| template <typename T ,int N\> <br>const Eigen::Matrix< T, [k](structmodel_1_1_permutation_without_repetition_3_011_01_4#variable-k), 2 *[N](test_straight_exp_8m#variable-n) > | **[permuteWithPlusMinusSign](structmodel_1_1_permutation_without_repetition_3_011_01_4#function-permutewithplusminussign)**(const Eigen::Matrix< T, 1, [N](test_straight_exp_8m#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[k](structmodel_1_1_permutation_without_repetition_3_011_01_4#variable-k)**  |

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

Updated on 2026-07-29 at 15:38:56 +0000
