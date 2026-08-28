---

![Diagram](images/classmodel_1_1_mesh_boundary_segment__inherit__graph.jpg)
title: model::MeshBoundarySegment
summary: Class template representing a straight line at the intersection of PlanarMeshFaces. 

---

# model::MeshBoundarySegment



Class template representing a straight line at the intersection of PlanarMeshFaces.  [More...](#detailed-description)


`#include <MeshBoundarySegment.h>`

Inherits from [model::FiniteLineSegment< dim >](structmodel_1_1_finite_line_segment)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](classmodel_1_1_mesh_boundary_segment#typedef-vectordim)**  |
| typedef [FiniteLineSegment](structmodel_1_1_finite_line_segment)< dim > | **[FiniteLineSegmentType](classmodel_1_1_mesh_boundary_segment#typedef-finitelinesegmenttype)**  |
| typedef [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > | **[PlanarMeshFaceType](classmodel_1_1_mesh_boundary_segment#typedef-planarmeshfacetype)**  |
| typedef std::set< const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > * > | **[FaceContainerType](classmodel_1_1_mesh_boundary_segment#typedef-facecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment#function-meshboundarysegment)**(const [VectorDim](classmodel_1_1_mesh_boundary_segment#typedef-vectordim) & p0, const [VectorDim](classmodel_1_1_mesh_boundary_segment#typedef-vectordim) & p1, const [PlanarMeshFaceType](classmodel_1_1_mesh_boundary_segment#typedef-planarmeshfacetype) *const face) |
| | **[MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment#function-meshboundarysegment)**(const [VectorDim](classmodel_1_1_mesh_boundary_segment#typedef-vectordim) & p0, const [VectorDim](classmodel_1_1_mesh_boundary_segment#typedef-vectordim) & p1, const [FaceContainerType](classmodel_1_1_mesh_boundary_segment#typedef-facecontainertype) & faces_in) |
| [VectorDim](classmodel_1_1_mesh_boundary_segment#typedef-vectordim) | **[periodicShift](classmodel_1_1_mesh_boundary_segment#function-periodicshift)**() const |
| [VectorDim](classmodel_1_1_mesh_boundary_segment#typedef-vectordim) | **[regionBoundaryNormal](classmodel_1_1_mesh_boundary_segment#function-regionboundarynormal)**(const int & k) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [FaceContainerType](classmodel_1_1_mesh_boundary_segment#typedef-facecontainertype) | **[faces](classmodel_1_1_mesh_boundary_segment#variable-faces)**  |
| const [VectorDim](classmodel_1_1_mesh_boundary_segment#typedef-vectordim) | **[outNormal](classmodel_1_1_mesh_boundary_segment#variable-outnormal)**  |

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

Updated on 2026-08-28 at 15:30:38 +0000
