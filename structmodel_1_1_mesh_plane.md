---

![Diagram](images/structmodel_1_1_mesh_plane__inherit__graph.jpg)
title: model::MeshPlane

---

# model::MeshPlane



 [More...](#detailed-description)


`#include <MeshPlane.h>`

Inherits from [model::StaticID< MeshPlane< dim > >](classmodel_1_1_static_i_d), [model::Plane< dim >](structmodel_1_1_plane)

Inherited by [model::GlidePlane< dim >](structmodel_1_1_glide_plane), [model::GrainBoundary< dim >](classmodel_1_1_grain_boundary)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::array< long int, dim+3 > | **[MeshPlaneKeyType](structmodel_1_1_mesh_plane#typedef-meshplanekeytype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_mesh_plane#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_mesh_plane#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_mesh_plane#typedef-matrixdim)**  |
| typedef std::pair< [VectorDim](structmodel_1_1_plane#typedef-vectordim), const [Simplex](classmodel_1_1_simplex)< dim, 1 > *const  > | **[RootType](structmodel_1_1_mesh_plane#typedef-roottype)**  |
| typedef std::deque< [RootType](structmodel_1_1_mesh_plane#typedef-roottype) > | **[RootContainerType](structmodel_1_1_mesh_plane#typedef-rootcontainertype)**  |
| typedef std::set< Eigen::Matrix< double, dim, 1 >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > > | **[UniquePointContainer](structmodel_1_1_mesh_plane#typedef-uniquepointcontainer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > | **[getFaceBoundary](structmodel_1_1_mesh_plane#function-getfaceboundary)**(const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > & face) |
| void | **[checkPlaneIntersections](structmodel_1_1_mesh_plane#function-checkplaneintersections)**(const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & temp) |
| [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > | **[sortMeshIntersections](structmodel_1_1_mesh_plane#function-sortmeshintersections)**(const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & mshInt) const |
| | **[MeshPlane](structmodel_1_1_mesh_plane#function-meshplane)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh, const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & p, const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & n) |
| | **[MeshPlane](structmodel_1_1_mesh_plane#function-meshplane)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh, const size_t & rID, const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & p, const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & n) |
| | **[MeshPlane](structmodel_1_1_mesh_plane#function-meshplane)**(const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > & face, const size_t & rID1, const size_t & rID2) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::pair< int, int > | **[regionIDs](structmodel_1_1_mesh_plane#variable-regionids)**  |
| const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > | **[meshIntersections](structmodel_1_1_mesh_plane#variable-meshintersections)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< MeshPlane< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< MeshPlane< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::Plane< dim >](structmodel_1_1_plane)**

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

**Public Attributes inherited from [model::Plane< dim >](structmodel_1_1_plane)**

|                | Name           |
| -------------- | -------------- |
| const [VectorDim](structmodel_1_1_plane#typedef-vectordim) | **[P](structmodel_1_1_plane#variable-p)**  |
| const [VectorDim](structmodel_1_1_plane#typedef-vectordim) | **[unitNormal](structmodel_1_1_plane#variable-unitnormal)**  |
| const [MatrixDim](structmodel_1_1_plane#typedef-matrixdim) | **[L2G](structmodel_1_1_plane#variable-l2g)**  |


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

Updated on 2026-08-20 at 20:47:03 +0000
