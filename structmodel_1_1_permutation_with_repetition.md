---
title: model::PermutationWithRepetition

---

# model::PermutationWithRepetition



 [More...](#detailed-description)


`#include <PermutationWithRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](Classes/structmodel_1_1_permutation_with_repetition.md#variable-k), [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)([N](Files/test_straight_exp_8m.md#variable-n), [k](Classes/structmodel_1_1_permutation_with_repetition.md#variable-k))> | **[permute](Classes/structmodel_1_1_permutation_with_repetition.md#function-permute)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[k](Classes/structmodel_1_1_permutation_with_repetition.md#variable-k)**  |

## Detailed Description

```cpp
template <int _k>
struct model::PermutationWithRepetition;
```

## Public Functions Documentation

### function permute

```cpp
template <typename T ,
int N>
static inline Eigen::Matrix< T, k, CTM::pow(N, k)> permute(
    const Eigen::Matrix< T, 1, N > & pool
)
```


## Public Attributes Documentation

### variable k

```cpp
static constexpr int k =_k;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000