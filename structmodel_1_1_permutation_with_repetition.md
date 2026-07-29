---

![Diagram](images/structmodel_1_1_permutation_with_repetition__coll__graph.jpg)
title: model::PermutationWithRepetition

---

# model::PermutationWithRepetition



 [More...](#detailed-description)


`#include <PermutationWithRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [k](structmodel_1_1_permutation_with_repetition#variable-k), [CTM::pow](structmodel_1_1_c_t_m#function-pow)([N](test_straight_exp_8m#variable-n), [k](structmodel_1_1_permutation_with_repetition#variable-k))> | **[permute](structmodel_1_1_permutation_with_repetition#function-permute)**(const Eigen::Matrix< T, 1, [N](test_straight_exp_8m#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[k](structmodel_1_1_permutation_with_repetition#variable-k)**  |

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

Updated on 2026-07-29 at 15:38:56 +0000
