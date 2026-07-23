---
title: model::MulticomponentExpander

---

# model::MulticomponentExpander



 [More...](#detailed-description)


`#include <MulticomponentExpander.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [c](Files/triangle_8cpp.md#variable-c), [c](Files/triangle_8cpp.md#variable-c) *[N](Files/test_straight_exp_8m.md#variable-n) > | **[expandSF](Classes/structmodel_1_1_multicomponent_expander.md#function-expandsf)**(const Eigen::Matrix< T, 1, [N](Files/test_straight_exp_8m.md#variable-n) > & m) |
| template <typename T ,int dim,int N\> <br>Eigen::Matrix< T, [c](Files/triangle_8cpp.md#variable-c) *dim, [c](Files/triangle_8cpp.md#variable-c) *[N](Files/test_straight_exp_8m.md#variable-n) > | **[expandSFgrad](Classes/structmodel_1_1_multicomponent_expander.md#function-expandsfgrad)**(const Eigen::Matrix< T, dim, [N](Files/test_straight_exp_8m.md#variable-n) > & m) |
| template <typename T ,int N\> <br>Eigen::Matrix< T,([c](Files/triangle_8cpp.md#variable-c) *([c](Files/triangle_8cpp.md#variable-c)+1))/2, [c](Files/triangle_8cpp.md#variable-c) *[N](Files/test_straight_exp_8m.md#variable-n) > | **[expandSFdef](Classes/structmodel_1_1_multicomponent_expander.md#function-expandsfdef)**(const Eigen::Matrix< T, [c](Files/triangle_8cpp.md#variable-c), [N](Files/test_straight_exp_8m.md#variable-n) > & m) |

## Detailed Description

```cpp
template <int c>
struct model::MulticomponentExpander;
```

## Public Functions Documentation

### function expandSF

```cpp
template <typename T ,
int N>
static inline Eigen::Matrix< T, c, c *N > expandSF(
    const Eigen::Matrix< T, 1, N > & m
)
```


### function expandSFgrad

```cpp
template <typename T ,
int dim,
int N>
static inline Eigen::Matrix< T, c *dim, c *N > expandSFgrad(
    const Eigen::Matrix< T, dim, N > & m
)
```


### function expandSFdef

```cpp
template <typename T ,
int N>
static inline Eigen::Matrix< T,(c *(c+1))/2, c *N > expandSFdef(
    const Eigen::Matrix< T, c, N > & m
)
```


\param[in] m matrix of shape function gradients the matrix of shape function symmetric gradients (in engineering sense, that is e_{ij}=u_{i,j} if i==j, but e_{ij}=u_{i,j}+u_{j,i} if i!=j)


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000