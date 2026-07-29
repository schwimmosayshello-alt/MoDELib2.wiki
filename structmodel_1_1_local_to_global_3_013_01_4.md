---

![Diagram](images/structmodel_1_1_local_to_global_3_013_01_4__coll__graph.jpg)
title: model::LocalToGlobal< 3 >

---

# model::LocalToGlobal< 3 >






`#include <Plane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_local_to_global_3_013_01_4#variable-dim), 1 > | **[VectorDim](structmodel_1_1_local_to_global_3_013_01_4#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_local_to_global_3_013_01_4#variable-dim), [dim](structmodel_1_1_local_to_global_3_013_01_4#variable-dim) > | **[MatrixDim](structmodel_1_1_local_to_global_3_013_01_4#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [MatrixDim](structmodel_1_1_local_to_global_3_013_01_4#typedef-matrixdim) | **[getL2G](structmodel_1_1_local_to_global_3_013_01_4#function-getl2g)**([VectorDim](structmodel_1_1_local_to_global_3_013_01_4#typedef-vectordim) z) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_local_to_global_3_013_01_4#variable-dim)**  |

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::LocalToGlobal< 3 >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::LocalToGlobal< 3 >::MatrixDim;
```


## Public Functions Documentation

### function getL2G

```cpp
static MatrixDim getL2G(
    VectorDim z
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
