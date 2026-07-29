---

![Diagram](images/structmodel_1_1_permutation_without_repetition__coll__graph.jpg)
title: model::PermutationWithoutRepetition

---

# model::PermutationWithoutRepetition



 [More...](#detailed-description)


`#include <PermutationWithoutRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[value](structmodel_1_1_permutation_without_repetition#function-value)**(int N) |
| template <typename T ,int M\> <br>Eigen::Matrix< T, 1, M-1 > | **[reducePool](structmodel_1_1_permutation_without_repetition#function-reducepool)**(const Eigen::Matrix< T, 1, M > & pool, const int & p) |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](triangle_8cpp#variable-k), [value](structmodel_1_1_permutation_without_repetition#function-value)([N](test_straight_exp_8m#variable-n))> | **[permute](structmodel_1_1_permutation_without_repetition#function-permute)**(const Eigen::Matrix< T, [N](test_straight_exp_8m#variable-n), 1 > & pool) |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](triangle_8cpp#variable-k), [value](structmodel_1_1_permutation_without_repetition#function-value)([N](test_straight_exp_8m#variable-n))> | **[permute](structmodel_1_1_permutation_without_repetition#function-permute)**(const Eigen::Matrix< T, 1, [N](test_straight_exp_8m#variable-n) > & pool) |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](triangle_8cpp#variable-k), [value](structmodel_1_1_permutation_without_repetition#function-value)([N](test_straight_exp_8m#variable-n)) *[CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, [k](triangle_8cpp#variable-k))> | **[permuteWithPlusMinusSign](structmodel_1_1_permutation_without_repetition#function-permutewithplusminussign)**(const Eigen::Matrix< T, [N](test_straight_exp_8m#variable-n), 1 > & pool) |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](triangle_8cpp#variable-k), [value](structmodel_1_1_permutation_without_repetition#function-value)([N](test_straight_exp_8m#variable-n)) *[CTM::pow](structmodel_1_1_c_t_m#function-pow)(2, [k](triangle_8cpp#variable-k))> | **[permuteWithPlusMinusSign](structmodel_1_1_permutation_without_repetition#function-permutewithplusminussign)**(const Eigen::Matrix< T, 1, [N](test_straight_exp_8m#variable-n) > & pool) |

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

Updated on 2026-07-29 at 15:53:54 +0000
