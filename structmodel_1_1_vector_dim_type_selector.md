---
title: model::VectorDimTypeSelector

---

# model::VectorDimTypeSelector



 [More...](#detailed-description)


`#include <Quadrature.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_vector_dim_type_selector.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](Classes/structmodel_1_1_vector_dim_type_selector.md#typedef-vectordim) | **[abscissa](Classes/structmodel_1_1_vector_dim_type_selector.md#function-abscissa)**(const short unsigned int & k, const Eigen::Matrix< double, dim, qOrder > & abscissas) |

## Detailed Description

```cpp
template <short unsigned int dim,
size_t qOrder>
struct model::VectorDimTypeSelector;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::VectorDimTypeSelector< dim, qOrder >::VectorDim;
```


## Public Functions Documentation

### function abscissa

```cpp
static inline const VectorDim abscissa(
    const short unsigned int & k,
    const Eigen::Matrix< double, dim, qOrder > & abscissas
)
```


-------------------------------

Updated on 2026-07-23 at 17:57:59 +0000