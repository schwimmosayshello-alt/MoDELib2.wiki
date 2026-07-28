---
title: model::Plane

---

# model::Plane



 [More...](#detailed-description)


`#include <Plane.h>`

Inherited by [model::MeshPlane< dim >](Classes/structmodel_1_1_mesh_plane.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_plane.md#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_plane.md#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Plane](Classes/structmodel_1_1_plane.md#function-plane)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & p, const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & n) |
| bool | **[contains](Classes/structmodel_1_1_plane.md#function-contains)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & P0) const |
| bool | **[isAbove](Classes/structmodel_1_1_plane.md#function-isabove)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & P0) const |
| bool | **[isBelow](Classes/structmodel_1_1_plane.md#function-isbelow)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & P0) const |
| [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) | **[snapToPlane](Classes/structmodel_1_1_plane.md#function-snaptoplane)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & P0) const |
| double | **[distanceTo](Classes/structmodel_1_1_plane.md#function-distanceto)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & P0) const |
| double | **[signedDistanceTo](Classes/structmodel_1_1_plane.md#function-signeddistanceto)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & P0) const |
| [VectorLowerDim](Classes/structmodel_1_1_plane.md#typedef-vectorlowerdim) | **[localPosition](Classes/structmodel_1_1_plane.md#function-localposition)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & point) const |
| [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) | **[globalPosition](Classes/structmodel_1_1_plane.md#function-globalposition)**(const [VectorLowerDim](Classes/structmodel_1_1_plane.md#typedef-vectorlowerdim) & point) const |
| [VectorLowerDim](Classes/structmodel_1_1_plane.md#typedef-vectorlowerdim) | **[localDirection](Classes/structmodel_1_1_plane.md#function-localdirection)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & dir) const |
| [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) | **[globalDirection](Classes/structmodel_1_1_plane.md#function-globaldirection)**(const [VectorLowerDim](Classes/structmodel_1_1_plane.md#typedef-vectorlowerdim) & dir) const |
| [MatrixDim](Classes/structmodel_1_1_plane.md#typedef-matrixdim) | **[getL2G](Classes/structmodel_1_1_plane.md#function-getl2g)**(const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & z) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_plane.md#variable-p)**  |
| const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) | **[unitNormal](Classes/structmodel_1_1_plane.md#variable-unitnormal)**  |
| const [MatrixDim](Classes/structmodel_1_1_plane.md#typedef-matrixdim) | **[L2G](Classes/structmodel_1_1_plane.md#variable-l2g)**  |

## Detailed Description

```cpp
template <int dim>
struct model::Plane;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::Plane< dim >::VectorDim;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::Plane< dim >::VectorLowerDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::Plane< dim >::MatrixDim;
```


## Public Functions Documentation

### function Plane

```cpp
Plane(
    const VectorDim & p,
    const VectorDim & n
)
```


### function contains

```cpp
bool contains(
    const VectorDim & P0
) const
```


### function isAbove

```cpp
bool isAbove(
    const VectorDim & P0
) const
```


true if the plane is above point P0.


### function isBelow

```cpp
bool isBelow(
    const VectorDim & P0
) const
```


true if the plane is below point P0.


### function snapToPlane

```cpp
VectorDim snapToPlane(
    const VectorDim & P0
) const
```


### function distanceTo

```cpp
double distanceTo(
    const VectorDim & P0
) const
```


### function signedDistanceTo

```cpp
double signedDistanceTo(
    const VectorDim & P0
) const
```


### function localPosition

```cpp
VectorLowerDim localPosition(
    const VectorDim & point
) const
```


### function globalPosition

```cpp
VectorDim globalPosition(
    const VectorLowerDim & point
) const
```


### function localDirection

```cpp
VectorLowerDim localDirection(
    const VectorDim & dir
) const
```


### function globalDirection

```cpp
VectorDim globalDirection(
    const VectorLowerDim & dir
) const
```


### function getL2G

```cpp
static MatrixDim getL2G(
    const VectorDim & z
)
```


## Public Attributes Documentation

### variable P

```cpp
const VectorDim P;
```


### variable unitNormal

```cpp
const VectorDim unitNormal;
```


### variable L2G

```cpp
const MatrixDim L2G;
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000