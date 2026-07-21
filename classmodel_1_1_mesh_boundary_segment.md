---
title: model::MeshBoundarySegment
summary: Class template representing a straight line at the intersection of PlanarMeshFaces. 

---

# model::MeshBoundarySegment



Class template representing a straight line at the intersection of PlanarMeshFaces.  [More...](#detailed-description)


`#include <MeshBoundarySegment.h>`

Inherits from [model::FiniteLineSegment< dim >](Classes/structmodel_1_1_finite_line_segment.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-vectordim)**  |
| typedef [FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)< dim > | **[FiniteLineSegmentType](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-finitelinesegmenttype)**  |
| typedef [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > | **[PlanarMeshFaceType](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-planarmeshfacetype)**  |
| typedef std::set< const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > * > | **[FaceContainerType](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-facecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MeshBoundarySegment](Classes/classmodel_1_1_mesh_boundary_segment.md#function-meshboundarysegment)**(const [VectorDim](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-vectordim) & p0, const [VectorDim](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-vectordim) & p1, const [PlanarMeshFaceType](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-planarmeshfacetype) *const face) |
| | **[MeshBoundarySegment](Classes/classmodel_1_1_mesh_boundary_segment.md#function-meshboundarysegment)**(const [VectorDim](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-vectordim) & p0, const [VectorDim](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-vectordim) & p1, const [FaceContainerType](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-facecontainertype) & faces_in) |
| [VectorDim](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-vectordim) | **[periodicShift](Classes/classmodel_1_1_mesh_boundary_segment.md#function-periodicshift)**() const |
| [VectorDim](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-vectordim) | **[regionBoundaryNormal](Classes/classmodel_1_1_mesh_boundary_segment.md#function-regionboundarynormal)**(const int & k) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [FaceContainerType](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-facecontainertype) | **[faces](Classes/classmodel_1_1_mesh_boundary_segment.md#variable-faces)**  |
| const [VectorDim](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-vectordim) | **[outNormal](Classes/classmodel_1_1_mesh_boundary_segment.md#variable-outnormal)**  |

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
class model::MeshBoundarySegment;
```

Class template representing a straight line at the intersection of PlanarMeshFaces. 
## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::MeshBoundarySegment< dim >::VectorDim;
```


### typedef FiniteLineSegmentType

```cpp
typedef FiniteLineSegment<dim> model::MeshBoundarySegment< dim >::FiniteLineSegmentType;
```


### typedef PlanarMeshFaceType

```cpp
typedef PlanarMeshFace<dim> model::MeshBoundarySegment< dim >::PlanarMeshFaceType;
```


### typedef FaceContainerType

```cpp
typedef std::set<const PlanarMeshFace<dim>*> model::MeshBoundarySegment< dim >::FaceContainerType;
```


## Public Functions Documentation

### function MeshBoundarySegment

```cpp
MeshBoundarySegment(
    const VectorDim & p0,
    const VectorDim & p1,
    const PlanarMeshFaceType *const face
)
```


### function MeshBoundarySegment

```cpp
MeshBoundarySegment(
    const VectorDim & p0,
    const VectorDim & p1,
    const FaceContainerType & faces_in
)
```


### function periodicShift

```cpp
VectorDim periodicShift() const
```


### function regionBoundaryNormal

```cpp
VectorDim regionBoundaryNormal(
    const int & k
) const
```


## Public Attributes Documentation

### variable faces

```cpp
const FaceContainerType faces;
```


### variable outNormal

```cpp
const VectorDim outNormal;
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000