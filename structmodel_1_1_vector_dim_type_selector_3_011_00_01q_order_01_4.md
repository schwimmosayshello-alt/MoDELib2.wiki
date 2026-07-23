---
title: model::VectorDimTypeSelector< 1, qOrder >

---

# model::VectorDimTypeSelector< 1, qOrder >



 [More...](#detailed-description)


`#include <Quadrature.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef double | **[VectorDim](Classes/structmodel_1_1_vector_dim_type_selector_3_011_00_01q_order_01_4.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](Classes/structmodel_1_1_vector_dim_type_selector_3_011_00_01q_order_01_4.md#typedef-vectordim) & | **[abscissa](Classes/structmodel_1_1_vector_dim_type_selector_3_011_00_01q_order_01_4.md#function-abscissa)**(const short unsigned int & k, const Eigen::Matrix< double, 1, qOrder > & abscissas) |

## Detailed Description

```cpp
template <size_t qOrder>
struct model::VectorDimTypeSelector< 1, qOrder >;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef double model::VectorDimTypeSelector< 1, qOrder >::VectorDim;
```


## Public Functions Documentation

### function abscissa

```cpp
static inline const VectorDim & abscissa(
    const short unsigned int & k,
    const Eigen::Matrix< double, 1, qOrder > & abscissas
)
```


-------------------------------

Updated on 2026-07-23 at 17:57:59 +0000