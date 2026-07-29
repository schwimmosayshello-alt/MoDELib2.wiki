---

![Diagram](images/structmodel_1_1_gram_schmidt__coll__graph.jpg)
title: model::GramSchmidt

---

# model::GramSchmidt






`#include <GramSchmidt.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <int dim\> <br>void | **[orthoNormalize](structmodel_1_1_gram_schmidt#function-orthonormalize)**([std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, 1 >> & NV, const double & tol =Eigen::NumTraits< double >::dummy_precision())<br>[A](class_a) class template that performs a modified Gram-Schmidt (MGS) orthonormalization (with reorthogonalization) of a given set of vectors in dimension dim.  |

## Public Functions Documentation

### function orthoNormalize

```cpp
template <int dim>
static inline void orthoNormalize(
    std::vector< Eigen::Matrix< double, dim, 1 >> & NV,
    const double & tol =Eigen::NumTraits< double >::dummy_precision()
)
```

[A](class_a) class template that performs a modified Gram-Schmidt (MGS) orthonormalization (with reorthogonalization) of a given set of vectors in dimension dim. 

-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
