---

![Diagram](images/structmodel_1_1_bounding_mesh_segments__inherit__graph.jpg)
title: model::BoundingMeshSegments

---

# model::BoundingMeshSegments



 [More...](#detailed-description)


`#include <MeshBoundarySegment.h>`

Inherits from std::vector< std::shared_ptr< MeshBoundarySegment< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_bounding_mesh_segments#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_bounding_mesh_segments#typedef-matrixdim)**  |
| typedef std::set< Eigen::Matrix< double, dim, 1 >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > > | **[UniquePointContainer](structmodel_1_1_bounding_mesh_segments#typedef-uniquepointcontainer)**  |
| typedef [MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment)< dim > | **[MeshBoundarySegmentType](structmodel_1_1_bounding_mesh_segments#typedef-meshboundarysegmenttype)**  |
| typedef [MeshBoundarySegmentType::FaceContainerType](classmodel_1_1_mesh_boundary_segment#typedef-facecontainertype) | **[FaceContainerType](structmodel_1_1_bounding_mesh_segments#typedef-facecontainertype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< std::shared_ptr< [MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment)< dim > > > | **[MeshBoundarySegmentContainerType](structmodel_1_1_bounding_mesh_segments#typedef-meshboundarysegmentcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[emplace_unique](structmodel_1_1_bounding_mesh_segments#function-emplace-unique)**(const [VectorDim](structmodel_1_1_bounding_mesh_segments#typedef-vectordim) & P0, const [VectorDim](structmodel_1_1_bounding_mesh_segments#typedef-vectordim) & P1, const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > *const face) |
| void | **[computeFaceIntersections](structmodel_1_1_bounding_mesh_segments#function-computefaceintersections)**(const [Plane](structmodel_1_1_plane)< dim > & plane, const std::shared_ptr< [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim >> & face) |
| void | **[sortIntersections](structmodel_1_1_bounding_mesh_segments#function-sortintersections)**(const [Plane](structmodel_1_1_plane)< dim > & plane) |
| | **[BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments#function-boundingmeshsegments)**() |
| | **[BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments#function-boundingmeshsegments)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh, const [Plane](structmodel_1_1_plane)< dim > & plane) |
| | **[BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments#function-boundingmeshsegments)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh, const size_t & rID, const [Plane](structmodel_1_1_plane)< dim > & plane) |
| std::set< const [MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment)< dim > * > | **[containingSegments](structmodel_1_1_bounding_mesh_segments#function-containingsegments)**(const [VectorDim](structmodel_1_1_bounding_mesh_segments#typedef-vectordim) & P) const |
| bool | **[contains](structmodel_1_1_bounding_mesh_segments#function-contains)**(const [VectorDim](structmodel_1_1_bounding_mesh_segments#typedef-vectordim) & P) const |
| const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & | **[boundingBoxSegments](structmodel_1_1_bounding_mesh_segments#function-boundingboxsegments)**() const |
| [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & | **[boundingBoxSegments](structmodel_1_1_bounding_mesh_segments#function-boundingboxsegments)**() |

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

Updated on 2026-10-02 at 16:59:02 +0000
