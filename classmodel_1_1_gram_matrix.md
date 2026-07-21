---
title: model::GramMatrix

---

# model::GramMatrix



 [More...](#detailed-description)


`#include <GramMatrix.h>`

Inherits from Eigen::Matrix< T, N, N >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <int dim\> <br>| **[GramMatrix](Classes/classmodel_1_1_gram_matrix.md#function-grammatrix)**(const std::array< Eigen::Matrix< T, dim, 1 >, [N](Files/test_straight_exp_8m.md#variable-n) > & a) |

## Detailed Description

```cpp
template <typename T ,
int N>
class model::GramMatrix;
```

## Public Functions Documentation

### function GramMatrix

```cpp
template <int dim>
inline GramMatrix(
    const std::array< Eigen::Matrix< T, dim, 1 >, N > & a
)
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000