---

![Diagram](images/structmodel_1_1_multicomponent_expander__coll__graph.jpg)
title: model::MulticomponentExpander

---

# model::MulticomponentExpander



 [More...](#detailed-description)


`#include <MulticomponentExpander.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T ,int N\> <br>Eigen::Matrix< T, [c](triangle_8cpp#variable-c), [c](triangle_8cpp#variable-c) *[N](test_straight_exp_8m#variable-n) > | **[expandSF](structmodel_1_1_multicomponent_expander#function-expandsf)**(const Eigen::Matrix< T, 1, [N](test_straight_exp_8m#variable-n) > & m) |
| template <typename T ,int dim,int N\> <br>Eigen::Matrix< T, [c](triangle_8cpp#variable-c) *dim, [c](triangle_8cpp#variable-c) *[N](test_straight_exp_8m#variable-n) > | **[expandSFgrad](structmodel_1_1_multicomponent_expander#function-expandsfgrad)**(const Eigen::Matrix< T, dim, [N](test_straight_exp_8m#variable-n) > & m) |
| template <typename T ,int N\> <br>Eigen::Matrix< T,([c](triangle_8cpp#variable-c) *([c](triangle_8cpp#variable-c)+1))/2, [c](triangle_8cpp#variable-c) *[N](test_straight_exp_8m#variable-n) > | **[expandSFdef](structmodel_1_1_multicomponent_expander#function-expandsfdef)**(const Eigen::Matrix< T, [c](triangle_8cpp#variable-c), [N](test_straight_exp_8m#variable-n) > & m) |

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

Updated on 2026-07-29 at 15:38:55 +0000
