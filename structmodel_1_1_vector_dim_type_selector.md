---

![Diagram](images/structmodel_1_1_vector_dim_type_selector__coll__graph.jpg)
title: model::VectorDimTypeSelector

---

# model::VectorDimTypeSelector



 [More...](#detailed-description)


`#include <Quadrature.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_vector_dim_type_selector#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](structmodel_1_1_vector_dim_type_selector#typedef-vectordim) | **[abscissa](structmodel_1_1_vector_dim_type_selector#function-abscissa)**(const short unsigned int & k, const Eigen::Matrix< double, dim, qOrder > & abscissas) |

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

Updated on 2026-07-29 at 15:38:56 +0000
