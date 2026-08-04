---

![Diagram](images/structmodel_1_1_plane__inherit__graph.jpg)
title: model::Plane

---

# model::Plane



 [More...](#detailed-description)


`#include <Plane.h>`

Inherited by [model::MeshPlane< dim >](structmodel_1_1_mesh_plane)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_plane#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_plane#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_plane#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Plane](structmodel_1_1_plane#function-plane)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & p, const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & n) |
| bool | **[contains](structmodel_1_1_plane#function-contains)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & P0) const |
| bool | **[isAbove](structmodel_1_1_plane#function-isabove)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & P0) const |
| bool | **[isBelow](structmodel_1_1_plane#function-isbelow)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & P0) const |
| [VectorDim](structmodel_1_1_plane#typedef-vectordim) | **[snapToPlane](structmodel_1_1_plane#function-snaptoplane)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & P0) const |
| double | **[distanceTo](structmodel_1_1_plane#function-distanceto)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & P0) const |
| double | **[signedDistanceTo](structmodel_1_1_plane#function-signeddistanceto)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & P0) const |
| [VectorLowerDim](structmodel_1_1_plane#typedef-vectorlowerdim) | **[localPosition](structmodel_1_1_plane#function-localposition)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & point) const |
| [VectorDim](structmodel_1_1_plane#typedef-vectordim) | **[globalPosition](structmodel_1_1_plane#function-globalposition)**(const [VectorLowerDim](structmodel_1_1_plane#typedef-vectorlowerdim) & point) const |
| [VectorLowerDim](structmodel_1_1_plane#typedef-vectorlowerdim) | **[localDirection](structmodel_1_1_plane#function-localdirection)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & dir) const |
| [VectorDim](structmodel_1_1_plane#typedef-vectordim) | **[globalDirection](structmodel_1_1_plane#function-globaldirection)**(const [VectorLowerDim](structmodel_1_1_plane#typedef-vectorlowerdim) & dir) const |
| [MatrixDim](structmodel_1_1_plane#typedef-matrixdim) | **[getL2G](structmodel_1_1_plane#function-getl2g)**(const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & z) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](structmodel_1_1_plane#typedef-vectordim) | **[P](structmodel_1_1_plane#variable-p)**  |
| const [VectorDim](structmodel_1_1_plane#typedef-vectordim) | **[unitNormal](structmodel_1_1_plane#variable-unitnormal)**  |
| const [MatrixDim](structmodel_1_1_plane#typedef-matrixdim) | **[L2G](structmodel_1_1_plane#variable-l2g)**  |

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

Updated on 2026-08-04 at 19:38:12 +0000
