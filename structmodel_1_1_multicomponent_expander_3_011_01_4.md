---
title: model::MulticomponentExpander< 1 >

---

# model::MulticomponentExpander< 1 >






`#include <MulticomponentExpander.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T ,int N\> <br>const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & | **[expandSF](Classes/structmodel_1_1_multicomponent_expander_3_011_01_4.md#function-expandsf)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & m) |
| template <typename T ,int dim,int N\> <br>const Eigen::Matrix< T, dim, [N](Files/test_straight_exp_8m.md#variable-n) > & | **[expandSFgrad](Classes/structmodel_1_1_multicomponent_expander_3_011_01_4.md#function-expandsfgrad)**(const Eigen::Matrix< T, dim, [N](Files/test_straight_exp_8m.md#variable-n) > & m) |
| template <typename T ,int N\> <br>const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & | **[expandSFdef](Classes/structmodel_1_1_multicomponent_expander_3_011_01_4.md#function-expandsfdef)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & m) |

## Public Functions Documentation

### function expandSF

```cpp
template <typename T ,
int N>
static inline const Eigen::Matrix< T, 1, N > & expandSF(
    const Eigen::Matrix< T, 1, N > & m
)
```


### function expandSFgrad

```cpp
template <typename T ,
int dim,
int N>
static inline const Eigen::Matrix< T, dim, N > & expandSFgrad(
    const Eigen::Matrix< T, dim, N > & m
)
```


### function expandSFdef

```cpp
template <typename T ,
int N>
static inline const Eigen::Matrix< T, 1, N > & expandSFdef(
    const Eigen::Matrix< T, 1, N > & m
)
```


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000