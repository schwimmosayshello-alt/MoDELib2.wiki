---
title: model::MeshLine

---

# model::MeshLine



 [More...](#detailed-description)


`#include <MeshLine.h>`

Inherits from [model::FiniteLineSegment< dim >](Classes/structmodel_1_1_finite_line_segment.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_mesh_line.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_mesh_line.md#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)< dim > | **[getFiniteLineSegment](Classes/structmodel_1_1_mesh_line.md#function-getfinitelinesegment)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh, const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & p, const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & d) |
| | **[MeshLine](Classes/structmodel_1_1_mesh_line.md#function-meshline)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh, const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & p, const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & d) |
| | **[MeshLine](Classes/structmodel_1_1_mesh_line.md#function-meshline)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh, const [Line](Classes/structmodel_1_1_line.md)< dim > & line) |

## Additional inherited members

**Public Functions inherited from [model::FiniteLineSegment< dim >](Classes/structmodel_1_1_finite_line_segment.md)**

|                | Name           |
| -------------- | -------------- |
| | **[FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md#function-finitelinesegment)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & p0, const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & p1) |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[snap](Classes/structmodel_1_1_finite_line_segment.md#function-snap)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & x) const |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[snapToInfiniteLine](Classes/structmodel_1_1_finite_line_segment.md#function-snaptoinfiniteline)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & x) const |
| [SegmentSegmentDistance](Classes/structmodel_1_1_segment_segment_distance.md)< dim > | **[distanceTo](Classes/structmodel_1_1_finite_line_segment.md#function-distanceto)**(const [FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)< dim > & other, const double & degeneracyValue =0.0) const |
| double | **[distanceTo](Classes/structmodel_1_1_finite_line_segment.md#function-distanceto)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & x) const |
| bool | **[contains](Classes/structmodel_1_1_finite_line_segment.md#function-contains)**(const [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) & x) const |
| double | **[length](Classes/structmodel_1_1_finite_line_segment.md#function-length)**() const |
| bool | **[hasZeroLength](Classes/structmodel_1_1_finite_line_segment.md#function-haszerolength)**() const |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[center](Classes/structmodel_1_1_finite_line_segment.md#function-center)**() const |

**Public Attributes inherited from [model::FiniteLineSegment< dim >](Classes/structmodel_1_1_finite_line_segment.md)**

|                | Name           |
| -------------- | -------------- |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[P0](Classes/structmodel_1_1_finite_line_segment.md#variable-p0)**  |
| [VectorDim](Classes/structmodel_1_1_finite_line_segment.md#typedef-vectordim) | **[P1](Classes/structmodel_1_1_finite_line_segment.md#variable-p1)**  |


## Detailed Description

```cpp
template <int dim>
struct model::MeshLine;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::MeshLine< dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::MeshLine< dim >::MatrixDim;
```


## Public Functions Documentation

### function getFiniteLineSegment

```cpp
static FiniteLineSegment< dim > getFiniteLineSegment(
    const SimplicialMesh< dim > & mesh,
    const VectorDim & p,
    const VectorDim & d
)
```


### function MeshLine

```cpp
MeshLine(
    const SimplicialMesh< dim > & mesh,
    const VectorDim & p,
    const VectorDim & d
)
```


### function MeshLine

```cpp
MeshLine(
    const SimplicialMesh< dim > & mesh,
    const Line< dim > & line
)
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000