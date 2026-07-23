---
title: model::GramSchmidt

---

# model::GramSchmidt






`#include <GramSchmidt.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <int dim\> <br>void | **[orthoNormalize](Classes/structmodel_1_1_gram_schmidt.md#function-orthonormalize)**([std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, 1 >> & NV, const double & tol =Eigen::NumTraits< double >::dummy_precision())<br>[A](Classes/class_a.md) class template that performs a modified Gram-Schmidt (MGS) orthonormalization (with reorthogonalization) of a given set of vectors in dimension dim.  |

## Public Functions Documentation

### function orthoNormalize

```cpp
template <int dim>
static inline void orthoNormalize(
    std::vector< Eigen::Matrix< double, dim, 1 >> & NV,
    const double & tol =Eigen::NumTraits< double >::dummy_precision()
)
```

[A](Classes/class_a.md) class template that performs a modified Gram-Schmidt (MGS) orthonormalization (with reorthogonalization) of a given set of vectors in dimension dim. 

-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000