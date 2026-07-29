---

![Diagram](images/structmodel_1_1_permutation_with_repetition_3_011_01_4__coll__graph.jpg)
title: model::PermutationWithRepetition< 1 >

---

# model::PermutationWithRepetition< 1 >






`#include <PermutationWithRepetition.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T ,int N\> <br>const Eigen::Matrix< T, [k](structmodel_1_1_permutation_with_repetition_3_011_01_4#variable-k), [CTM::pow](structmodel_1_1_c_t_m#function-pow)([N](test_straight_exp_8m#variable-n), [k](structmodel_1_1_permutation_with_repetition_3_011_01_4#variable-k))> & | **[permute](structmodel_1_1_permutation_with_repetition_3_011_01_4#function-permute)**(const Eigen::Matrix< T, 1, [N](test_straight_exp_8m#variable-n) > & pool) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[k](structmodel_1_1_permutation_with_repetition_3_011_01_4#variable-k)**  |

## Public Functions Documentation

### function permute

```cpp
template <typename T ,
int N>
static inline const Eigen::Matrix< T, k, CTM::pow(N, k)> & permute(
    const Eigen::Matrix< T, 1, N > & pool
)
```


## Public Attributes Documentation

### variable k

```cpp
static constexpr int k =1;
```


-------------------------------

Updated on 2026-07-29 at 15:53:54 +0000
