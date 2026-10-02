---

![Diagram](images/classmodel_1_1_gram_matrix__inherit__graph.jpg)
title: model::GramMatrix

---

# model::GramMatrix



 [More...](#detailed-description)


`#include <GramMatrix.h>`

Inherits from Eigen::Matrix< T, N, N >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <int dim\> <br>| **[GramMatrix](classmodel_1_1_gram_matrix#function-grammatrix)**(const std::array< Eigen::Matrix< T, dim, 1 >, [N](test_straight_exp_8m#variable-n) > & a) |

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

Updated on 2026-10-02 at 16:59:02 +0000
