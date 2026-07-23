---
title: model::MeshPlane

---

# model::MeshPlane



 [More...](#detailed-description)


`#include <MeshPlane.h>`

Inherits from [model::StaticID< MeshPlane< dim > >](Classes/classmodel_1_1_static_i_d.md), [model::Plane< dim >](Classes/structmodel_1_1_plane.md)

Inherited by [model::GlidePlane< dim >](Classes/structmodel_1_1_glide_plane.md), [model::GrainBoundary< dim >](Classes/classmodel_1_1_grain_boundary.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::array< long int, dim+3 > | **[MeshPlaneKeyType](Classes/structmodel_1_1_mesh_plane.md#typedef-meshplanekeytype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_mesh_plane.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_mesh_plane.md#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_mesh_plane.md#typedef-matrixdim)**  |
| typedef std::pair< [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim), const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, 1 > *const  > | **[RootType](Classes/structmodel_1_1_mesh_plane.md#typedef-roottype)**  |
| typedef std::deque< [RootType](Classes/structmodel_1_1_mesh_plane.md#typedef-roottype) > | **[RootContainerType](Classes/structmodel_1_1_mesh_plane.md#typedef-rootcontainertype)**  |
| typedef std::set< Eigen::Matrix< double, dim, 1 >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > > | **[UniquePointContainer](Classes/structmodel_1_1_mesh_plane.md#typedef-uniquepointcontainer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > | **[getFaceBoundary](Classes/structmodel_1_1_mesh_plane.md#function-getfaceboundary)**(const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > & face) |
| void | **[checkPlaneIntersections](Classes/structmodel_1_1_mesh_plane.md#function-checkplaneintersections)**(const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & temp) |
| [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > | **[sortMeshIntersections](Classes/structmodel_1_1_mesh_plane.md#function-sortmeshintersections)**(const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & mshInt) const |
| | **[MeshPlane](Classes/structmodel_1_1_mesh_plane.md#function-meshplane)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh, const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & p, const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & n) |
| | **[MeshPlane](Classes/structmodel_1_1_mesh_plane.md#function-meshplane)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh, const size_t & rID, const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & p, const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & n) |
| | **[MeshPlane](Classes/structmodel_1_1_mesh_plane.md#function-meshplane)**(const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > & face, const size_t & rID1, const size_t & rID2) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::pair< int, int > | **[regionIDs](Classes/structmodel_1_1_mesh_plane.md#variable-regionids)**  |
| const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > | **[meshIntersections](Classes/structmodel_1_1_mesh_plane.md#variable-meshintersections)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< MeshPlane< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< MeshPlane< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::Plane< dim >](Classes/structmodel_1_1_plane.md)**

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

**Public Attributes inherited from [model::Plane< dim >](Classes/structmodel_1_1_plane.md)**

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_plane.md#variable-p)**  |
| const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) | **[unitNormal](Classes/structmodel_1_1_plane.md#variable-unitnormal)**  |
| const [MatrixDim](Classes/structmodel_1_1_plane.md#typedef-matrixdim) | **[L2G](Classes/structmodel_1_1_plane.md#variable-l2g)**  |


## Detailed Description

```cpp
template <int dim>
struct model::MeshPlane;
```

## Public Types Documentation

### typedef MeshPlaneKeyType

```cpp
typedef std::array<long int,dim+3> model::MeshPlane< dim >::MeshPlaneKeyType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::MeshPlane< dim >::VectorDim;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::MeshPlane< dim >::VectorLowerDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::MeshPlane< dim >::MatrixDim;
```


### typedef RootType

```cpp
typedef std::pair<VectorDim,const Simplex<dim,1>* const> model::MeshPlane< dim >::RootType;
```


### typedef RootContainerType

```cpp
typedef std::deque<RootType> model::MeshPlane< dim >::RootContainerType;
```


### typedef UniquePointContainer

```cpp
typedef std::set<Eigen::Matrix<double,dim,1>,CompareVectorsByComponent<double,dim,float> > model::MeshPlane< dim >::UniquePointContainer;
```


## Public Functions Documentation

### function getFaceBoundary

```cpp
static BoundingMeshSegments< dim > getFaceBoundary(
    const PlanarMeshFace< dim > & face
)
```


### function checkPlaneIntersections

```cpp
static void checkPlaneIntersections(
    const BoundingMeshSegments< dim > & temp
)
```


### function sortMeshIntersections

```cpp
BoundingMeshSegments< dim > sortMeshIntersections(
    const BoundingMeshSegments< dim > & mshInt
) const
```


### function MeshPlane

```cpp
MeshPlane(
    const SimplicialMesh< dim > & mesh,
    const VectorDim & p,
    const VectorDim & n
)
```


mesh

rIDthe region ID where the plane is defined 

pposition of the plane 

nnormal to the plane Constructor for plane internal to a mesh region


### function MeshPlane

```cpp
MeshPlane(
    const SimplicialMesh< dim > & mesh,
    const size_t & rID,
    const VectorDim & p,
    const VectorDim & n
)
```


mesh

rIDthe region ID where the plane is defined 

pposition of the plane 

nnormal to the plane Constructor for plane internal to a mesh region


### function MeshPlane

```cpp
MeshPlane(
    const PlanarMeshFace< dim > & face,
    const size_t & rID1,
    const size_t & rID2
)
```


## Public Attributes Documentation

### variable regionIDs

```cpp
const std::pair< int, int > regionIDs;
```


### variable meshIntersections

```cpp
const BoundingMeshSegments< dim > meshIntersections;
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000