---
title: model::PermutationWithoutRepetition

---

# model::PermutationWithoutRepetition



 [More...](#detailed-description)


`#include <PermutationWithoutRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[value](Classes/structmodel_1_1_permutation_without_repetition.md#function-value)**(int N) |
| template <typename T ,int M\> <br>Eigen::Matrix< T, 1, M-1 > | **[reducePool](Classes/structmodel_1_1_permutation_without_repetition.md#function-reducepool)**(const Eigen::Matrix< T, 1, M > & pool, const int & p) |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](Files/triangle_8cpp.md#variable-k), [value](Classes/structmodel_1_1_permutation_without_repetition.md#function-value)([N](Files/test_straight_exp_8m.md#variable-n))> | **[permute](Classes/structmodel_1_1_permutation_without_repetition.md#function-permute)**(const Eigen::Matrix< T, [N](Files/test_straight_exp_8m.md#variable-n), 1 > & pool) |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](Files/triangle_8cpp.md#variable-k), [value](Classes/structmodel_1_1_permutation_without_repetition.md#function-value)([N](Files/test_straight_exp_8m.md#variable-n))> | **[permute](Classes/structmodel_1_1_permutation_without_repetition.md#function-permute)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & pool) |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](Files/triangle_8cpp.md#variable-k), [value](Classes/structmodel_1_1_permutation_without_repetition.md#function-value)([N](Files/test_straight_exp_8m.md#variable-n)) *[CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, [k](Files/triangle_8cpp.md#variable-k))> | **[permuteWithPlusMinusSign](Classes/structmodel_1_1_permutation_without_repetition.md#function-permutewithplusminussign)**(const Eigen::Matrix< T, [N](Files/test_straight_exp_8m.md#variable-n), 1 > & pool) |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](Files/triangle_8cpp.md#variable-k), [value](Classes/structmodel_1_1_permutation_without_repetition.md#function-value)([N](Files/test_straight_exp_8m.md#variable-n)) *[CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, [k](Files/triangle_8cpp.md#variable-k))> | **[permuteWithPlusMinusSign](Classes/structmodel_1_1_permutation_without_repetition.md#function-permutewithplusminussign)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & pool) |

## Detailed Description

```cpp
template <int k>
struct model::PermutationWithoutRepetition;
```

## Public Functions Documentation

### function value

```cpp
static inline constexpr int value(
    int N
)
```


### function reducePool

```cpp
template <typename T ,
int M>
static inline Eigen::Matrix< T, 1, M-1 > reducePool(
    const Eigen::Matrix< T, 1, M > & pool,
    const int & p
)
```


### function permute

```cpp
template <typename T ,
int N>
static inline Eigen::Matrix< T, k, value(N)> permute(
    const Eigen::Matrix< T, N, 1 > & pool
)
```


### function permute

```cpp
template <typename T ,
int N>
static inline Eigen::Matrix< T, k, value(N)> permute(
    const Eigen::Matrix< T, 1, N > & pool
)
```


### function permuteWithPlusMinusSign

```cpp
template <typename T ,
int N>
static inline Eigen::Matrix< T, k, value(N) *CTM::pow(2, k)> permuteWithPlusMinusSign(
    const Eigen::Matrix< T, N, 1 > & pool
)
```


### function permuteWithPlusMinusSign

```cpp
template <typename T ,
int N>
static inline Eigen::Matrix< T, k, value(N) *CTM::pow(2, k)> permuteWithPlusMinusSign(
    const Eigen::Matrix< T, 1, N > & pool
)
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000