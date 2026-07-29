---

![Diagram](images/classmodel_1_1_grain_boundary__inherit__graph.jpg)
title: model::GrainBoundary

---

# model::GrainBoundary



 [More...](#detailed-description)


`#include <GrainBoundary.h>`

Inherits from [model::MeshPlane< dim >](structmodel_1_1_mesh_plane), std::map< size_t, const Grain< dim > *const >, std::map< size_t, const Eigen::Matrix< double, dim, 1 > >, [model::StaticID< MeshPlane< dim > >](classmodel_1_1_static_i_d), [model::Plane< dim >](structmodel_1_1_plane)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GrainBoundary](classmodel_1_1_grain_boundary#function-grainboundary)**(const [MeshRegionBoundaryType](structmodel_1_1_mesh_region_boundary) & regionbnd_in, const std::shared_ptr< [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim >> & face_in, const [Grain](classmodel_1_1_grain)< dim > & grainFirst, const [Grain](classmodel_1_1_grain)< dim > & grainSecond) |
| const GrainContainerType & | **[grains](classmodel_1_1_grain_boundary#function-grains)**() const |
| const [Grain](classmodel_1_1_grain)< dim > & | **[grain](classmodel_1_1_grain_boundary#function-grain)**(const size_t & k) const |
| const OutNormalContainerType & | **[outNormals](classmodel_1_1_grain_boundary#function-outnormals)**() const |
| const VectorDimD & | **[outNormal](classmodel_1_1_grain_boundary#function-outnormal)**(const size_t & k) const |
| const VectorDimD & | **[crystallographicRotationAxis](classmodel_1_1_grain_boundary#function-crystallographicrotationaxis)**() const |
| const VectorDimD & | **[rotationAxis](classmodel_1_1_grain_boundary#function-rotationaxis)**() const |
| double | **[rotationAngle](classmodel_1_1_grain_boundary#function-rotationangle)**() const |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_grain_boundary#function-tag)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[use_GBdislocations](classmodel_1_1_grain_boundary#variable-use-gbdislocations)**  |
| const [MeshRegionBoundaryType](structmodel_1_1_mesh_region_boundary) & | **[regionBoundary](classmodel_1_1_grain_boundary#variable-regionboundary)**  |
| const std::shared_ptr< [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > > & | **[face](classmodel_1_1_grain_boundary#variable-face)**  |
| const std::pair< int, int > & | **[grainBndID](classmodel_1_1_grain_boundary#variable-grainbndid)**  |

## Additional inherited members

**Public Types inherited from [model::MeshPlane< dim >](structmodel_1_1_mesh_plane)**

|                | Name           |
| -------------- | -------------- |
| typedef std::array< long int, dim+3 > | **[MeshPlaneKeyType](structmodel_1_1_mesh_plane#typedef-meshplanekeytype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_mesh_plane#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_mesh_plane#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_mesh_plane#typedef-matrixdim)**  |
| typedef std::pair< [VectorDim](structmodel_1_1_plane#typedef-vectordim), const [Simplex](classmodel_1_1_simplex)< dim, 1 > *const  > | **[RootType](structmodel_1_1_mesh_plane#typedef-roottype)**  |
| typedef std::deque< [RootType](structmodel_1_1_mesh_plane#typedef-roottype) > | **[RootContainerType](structmodel_1_1_mesh_plane#typedef-rootcontainertype)**  |
| typedef std::set< Eigen::Matrix< double, dim, 1 >, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > > | **[UniquePointContainer](structmodel_1_1_mesh_plane#typedef-uniquepointcontainer)**  |

**Public Functions inherited from [model::MeshPlane< dim >](structmodel_1_1_mesh_plane)**

|                | Name           |
| -------------- | -------------- |
| [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > | **[getFaceBoundary](structmodel_1_1_mesh_plane#function-getfaceboundary)**(const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > & face) |
| void | **[checkPlaneIntersections](structmodel_1_1_mesh_plane#function-checkplaneintersections)**(const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & temp) |
| [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > | **[sortMeshIntersections](structmodel_1_1_mesh_plane#function-sortmeshintersections)**(const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & mshInt) const |
| | **[MeshPlane](structmodel_1_1_mesh_plane#function-meshplane)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh, const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & p, const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & n) |
| | **[MeshPlane](structmodel_1_1_mesh_plane#function-meshplane)**(const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > & mesh, const size_t & rID, const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & p, const [VectorDim](structmodel_1_1_plane#typedef-vectordim) & n) |
| | **[MeshPlane](structmodel_1_1_mesh_plane#function-meshplane)**(const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > & face, const size_t & rID1, const size_t & rID2) |

**Public Attributes inherited from [model::MeshPlane< dim >](structmodel_1_1_mesh_plane)**

|                | Name           |
| -------------- | -------------- |
| const std::pair< int, int > | **[regionIDs](structmodel_1_1_mesh_plane#variable-regionids)**  |
| const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > | **[meshIntersections](structmodel_1_1_mesh_plane#variable-meshintersections)**  |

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

**Public Types inherited from [model::Plane< dim >](structmodel_1_1_plane)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_plane#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_plane#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_plane#typedef-matrixdim)**  |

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
class model::GrainBoundary;
```

## Public Functions Documentation

### function GrainBoundary

```cpp
GrainBoundary(
    const MeshRegionBoundaryType & regionbnd_in,
    const std::shared_ptr< PlanarMeshFace< dim >> & face_in,
    const Grain< dim > & grainFirst,
    const Grain< dim > & grainSecond
)
```


### function grains

```cpp
const GrainContainerType & grains() const
```


### function grain

```cpp
const Grain< dim > & grain(
    const size_t & k
) const
```


### function outNormals

```cpp
const OutNormalContainerType & outNormals() const
```


### function outNormal

```cpp
const VectorDimD & outNormal(
    const size_t & k
) const
```


### function crystallographicRotationAxis

```cpp
const VectorDimD & crystallographicRotationAxis() const
```


### function rotationAxis

```cpp
const VectorDimD & rotationAxis() const
```


### function rotationAngle

```cpp
double rotationAngle() const
```


### function tag

```cpp
std::string tag() const
```


## Public Attributes Documentation

### variable use_GBdislocations

```cpp
static bool use_GBdislocations =false;
```


### variable regionBoundary

```cpp
const MeshRegionBoundaryType & regionBoundary;
```


### variable face

```cpp
const std::shared_ptr< PlanarMeshFace< dim > > & face;
```


### variable grainBndID

```cpp
const std::pair< int, int > & grainBndID;
```


-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
