---

![Diagram](images/structmodel_1_1_mesh_line__inherit__graph.jpg)
title: model::MeshLine

---

# model::MeshLine



 [More...](#detailed-description)


`#include <MeshLine.h>`

Inherits from [model::FiniteLineSegment< dim >](structmodel_1_1_finite_line_segment)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_mesh_line#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_mesh_line#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [FiniteLineSegment](structmodel_1_1_finite_line_segment)< dim > | **[getFiniteLineSegment](structmodel_1_1_mesh_line#function-getfinitelinesegment)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh, const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & p, const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & d) |
| | **[MeshLine](structmodel_1_1_mesh_line#function-meshline)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh, const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & p, const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & d) |
| | **[MeshLine](structmodel_1_1_mesh_line#function-meshline)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh, const [Line](structmodel_1_1_line)< dim > & line) |

## Additional inherited members

**Public Functions inherited from [model::FiniteLineSegment< dim >](structmodel_1_1_finite_line_segment)**

|                | Name           |
| -------------- | -------------- |
| | **[FiniteLineSegment](structmodel_1_1_finite_line_segment#function-finitelinesegment)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & p0, const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & p1) |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[snap](structmodel_1_1_finite_line_segment#function-snap)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & x) const |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[snapToInfiniteLine](structmodel_1_1_finite_line_segment#function-snaptoinfiniteline)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & x) const |
| [SegmentSegmentDistance](structmodel_1_1_segment_segment_distance)< dim > | **[distanceTo](structmodel_1_1_finite_line_segment#function-distanceto)**(const [FiniteLineSegment](structmodel_1_1_finite_line_segment)< dim > & other, const double & degeneracyValue =0.0) const |
| double | **[distanceTo](structmodel_1_1_finite_line_segment#function-distanceto)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & x) const |
| bool | **[contains](structmodel_1_1_finite_line_segment#function-contains)**(const [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) & x) const |
| double | **[length](structmodel_1_1_finite_line_segment#function-length)**() const |
| bool | **[hasZeroLength](structmodel_1_1_finite_line_segment#function-haszerolength)**() const |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[center](structmodel_1_1_finite_line_segment#function-center)**() const |

**Public Attributes inherited from [model::FiniteLineSegment< dim >](structmodel_1_1_finite_line_segment)**

|                | Name           |
| -------------- | -------------- |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[P0](structmodel_1_1_finite_line_segment#variable-p0)**  |
| [VectorDim](structmodel_1_1_finite_line_segment#typedef-vectordim) | **[P1](structmodel_1_1_finite_line_segment#variable-p1)**  |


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

Updated on 2026-07-29 at 15:53:54 +0000
