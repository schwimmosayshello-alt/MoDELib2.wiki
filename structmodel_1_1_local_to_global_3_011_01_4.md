---

![Diagram](images/structmodel_1_1_local_to_global_3_011_01_4__coll__graph.jpg)
title: model::LocalToGlobal< 1 >

---

# model::LocalToGlobal< 1 >






`#include <Plane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_local_to_global_3_011_01_4#variable-dim), 1 > | **[VectorDim](structmodel_1_1_local_to_global_3_011_01_4#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_local_to_global_3_011_01_4#variable-dim), [dim](structmodel_1_1_local_to_global_3_011_01_4#variable-dim) > | **[MatrixDim](structmodel_1_1_local_to_global_3_011_01_4#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [MatrixDim](structmodel_1_1_local_to_global_3_011_01_4#typedef-matrixdim) | **[getL2G](structmodel_1_1_local_to_global_3_011_01_4#function-getl2g)**(const [VectorDim](structmodel_1_1_local_to_global_3_011_01_4#typedef-vectordim) & ) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_local_to_global_3_011_01_4#variable-dim)**  |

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

Updated on 2026-07-29 at 15:48:48 +0000
