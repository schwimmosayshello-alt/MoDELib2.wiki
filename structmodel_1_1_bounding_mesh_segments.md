---
title: model::BoundingMeshSegments

---

# model::BoundingMeshSegments



 [More...](#detailed-description)


`#include <MeshBoundarySegment.h>`

Inherits from std::vector< std::shared_ptr< MeshBoundarySegment< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-matrixdim)**  |
| typedef std::set< Eigen::Matrix< double, dim, 1 >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > > | **[UniquePointContainer](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-uniquepointcontainer)**  |
| typedef [MeshBoundarySegment](Classes/classmodel_1_1_mesh_boundary_segment.md)< dim > | **[MeshBoundarySegmentType](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-meshboundarysegmenttype)**  |
| typedef [MeshBoundarySegmentType::FaceContainerType](Classes/classmodel_1_1_mesh_boundary_segment.md#typedef-facecontainertype) | **[FaceContainerType](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-facecontainertype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::shared_ptr< [MeshBoundarySegment](Classes/classmodel_1_1_mesh_boundary_segment.md)< dim > > > | **[MeshBoundarySegmentContainerType](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-meshboundarysegmentcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[emplace_unique](Classes/structmodel_1_1_bounding_mesh_segments.md#function-emplace-unique)**(const [VectorDim](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-vectordim) & P0, const [VectorDim](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-vectordim) & P1, const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > *const face) |
| void | **[computeFaceIntersections](Classes/structmodel_1_1_bounding_mesh_segments.md#function-computefaceintersections)**(const [Plane](Classes/structmodel_1_1_plane.md)< dim > & plane, const std::shared_ptr< [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim >> & face) |
| void | **[sortIntersections](Classes/structmodel_1_1_bounding_mesh_segments.md#function-sortintersections)**(const [Plane](Classes/structmodel_1_1_plane.md)< dim > & plane) |
| | **[BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md#function-boundingmeshsegments)**() |
| | **[BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md#function-boundingmeshsegments)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh, const [Plane](Classes/structmodel_1_1_plane.md)< dim > & plane) |
| | **[BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md#function-boundingmeshsegments)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh, const size_t & rID, const [Plane](Classes/structmodel_1_1_plane.md)< dim > & plane) |
| std::set< const [MeshBoundarySegment](Classes/classmodel_1_1_mesh_boundary_segment.md)< dim > * > | **[containingSegments](Classes/structmodel_1_1_bounding_mesh_segments.md#function-containingsegments)**(const [VectorDim](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-vectordim) & P) const |
| bool | **[contains](Classes/structmodel_1_1_bounding_mesh_segments.md#function-contains)**(const [VectorDim](Classes/structmodel_1_1_bounding_mesh_segments.md#typedef-vectordim) & P) const |
| const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & | **[boundingBoxSegments](Classes/structmodel_1_1_bounding_mesh_segments.md#function-boundingboxsegments)**() const |
| [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & | **[boundingBoxSegments](Classes/structmodel_1_1_bounding_mesh_segments.md#function-boundingboxsegments)**() |

## Detailed Description

```cpp
template <int dim>
struct model::BoundingMeshSegments;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::BoundingMeshSegments< dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::BoundingMeshSegments< dim >::MatrixDim;
```


### typedef UniquePointContainer

```cpp
typedef std::set<Eigen::Matrix<double,dim,1>,CompareVectorsByComponent<double,dim,float> > model::BoundingMeshSegments< dim >::UniquePointContainer;
```


### typedef MeshBoundarySegmentType

```cpp
typedef MeshBoundarySegment<dim> model::BoundingMeshSegments< dim >::MeshBoundarySegmentType;
```


### typedef FaceContainerType

```cpp
typedef MeshBoundarySegmentType::FaceContainerType model::BoundingMeshSegments< dim >::FaceContainerType;
```


### typedef MeshBoundarySegmentContainerType

```cpp
typedef std::vector<std::shared_ptr<MeshBoundarySegment<dim> > > model::BoundingMeshSegments< dim >::MeshBoundarySegmentContainerType;
```


## Public Functions Documentation

### function emplace_unique

```cpp
void emplace_unique(
    const VectorDim & P0,
    const VectorDim & P1,
    const PlanarMeshFace< dim > *const face
)
```


### function computeFaceIntersections

```cpp
void computeFaceIntersections(
    const Plane< dim > & plane,
    const std::shared_ptr< PlanarMeshFace< dim >> & face
)
```


### function sortIntersections

```cpp
void sortIntersections(
    const Plane< dim > & plane
)
```


### function BoundingMeshSegments

```cpp
BoundingMeshSegments()
```


### function BoundingMeshSegments

```cpp
BoundingMeshSegments(
    const SimplicialMesh< dim > & mesh,
    const Plane< dim > & plane
)
```


### function BoundingMeshSegments

```cpp
BoundingMeshSegments(
    const SimplicialMesh< dim > & mesh,
    const size_t & rID,
    const Plane< dim > & plane
)
```


### function containingSegments

```cpp
std::set< const MeshBoundarySegment< dim > * > containingSegments(
    const VectorDim & P
) const
```


### function contains

```cpp
bool contains(
    const VectorDim & P
) const
```


### function boundingBoxSegments

```cpp
const BoundingMeshSegments< dim > & boundingBoxSegments() const
```


### function boundingBoxSegments

```cpp
BoundingMeshSegments< dim > & boundingBoxSegments()
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000