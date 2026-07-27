---
title: model::LocalToGlobal< 1 >

---

# model::LocalToGlobal< 1 >






`#include <Plane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_local_to_global_3_011_01_4.md#variable-dim), 1 > | **[VectorDim](Classes/structmodel_1_1_local_to_global_3_011_01_4.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_local_to_global_3_011_01_4.md#variable-dim), [dim](Classes/structmodel_1_1_local_to_global_3_011_01_4.md#variable-dim) > | **[MatrixDim](Classes/structmodel_1_1_local_to_global_3_011_01_4.md#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [MatrixDim](Classes/structmodel_1_1_local_to_global_3_011_01_4.md#typedef-matrixdim) | **[getL2G](Classes/structmodel_1_1_local_to_global_3_011_01_4.md#function-getl2g)**(const [VectorDim](Classes/structmodel_1_1_local_to_global_3_011_01_4.md#typedef-vectordim) & ) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_local_to_global_3_011_01_4.md#variable-dim)**  |

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::LocalToGlobal< 1 >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::LocalToGlobal< 1 >::MatrixDim;
```


## Public Functions Documentation

### function getL2G

```cpp
static MatrixDim getL2G(
    const VectorDim & 
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =1;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000