---
title: model::GrainBoundary

---

# model::GrainBoundary



 [More...](#detailed-description)


`#include <GrainBoundary.h>`

Inherits from [model::MeshPlane< dim >](Classes/structmodel_1_1_mesh_plane.md), std::map< size_t, const Grain< dim > *const >, std::map< size_t, const Eigen::Matrix< double, dim, 1 > >, [model::StaticID< MeshPlane< dim > >](Classes/classmodel_1_1_static_i_d.md), [model::Plane< dim >](Classes/structmodel_1_1_plane.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GrainBoundary](Classes/classmodel_1_1_grain_boundary.md#function-grainboundary)**(const [MeshRegionBoundaryType](Classes/structmodel_1_1_mesh_region_boundary.md) & regionbnd_in, const std::shared_ptr< [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim >> & face_in, const [Grain](Classes/classmodel_1_1_grain.md)< dim > & grainFirst, const [Grain](Classes/classmodel_1_1_grain.md)< dim > & grainSecond) |
| const GrainContainerType & | **[grains](Classes/classmodel_1_1_grain_boundary.md#function-grains)**() const |
| const [Grain](Classes/classmodel_1_1_grain.md)< dim > & | **[grain](Classes/classmodel_1_1_grain_boundary.md#function-grain)**(const size_t & k) const |
| const OutNormalContainerType & | **[outNormals](Classes/classmodel_1_1_grain_boundary.md#function-outnormals)**() const |
| const VectorDimD & | **[outNormal](Classes/classmodel_1_1_grain_boundary.md#function-outnormal)**(const size_t & k) const |
| const VectorDimD & | **[crystallographicRotationAxis](Classes/classmodel_1_1_grain_boundary.md#function-crystallographicrotationaxis)**() const |
| const VectorDimD & | **[rotationAxis](Classes/classmodel_1_1_grain_boundary.md#function-rotationaxis)**() const |
| double | **[rotationAngle](Classes/classmodel_1_1_grain_boundary.md#function-rotationangle)**() const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_grain_boundary.md#function-tag)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[use_GBdislocations](Classes/classmodel_1_1_grain_boundary.md#variable-use-gbdislocations)**  |
| const [MeshRegionBoundaryType](Classes/structmodel_1_1_mesh_region_boundary.md) & | **[regionBoundary](Classes/classmodel_1_1_grain_boundary.md#variable-regionboundary)**  |
| const std::shared_ptr< [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > > & | **[face](Classes/classmodel_1_1_grain_boundary.md#variable-face)**  |
| const std::pair< int, int > & | **[grainBndID](Classes/classmodel_1_1_grain_boundary.md#variable-grainbndid)**  |

## Additional inherited members

**Public Types inherited from [model::MeshPlane< dim >](Classes/structmodel_1_1_mesh_plane.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::array< long int, dim+3 > | **[MeshPlaneKeyType](Classes/structmodel_1_1_mesh_plane.md#typedef-meshplanekeytype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_mesh_plane.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_mesh_plane.md#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_mesh_plane.md#typedef-matrixdim)**  |
| typedef std::pair< [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim), const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, 1 > *const  > | **[RootType](Classes/structmodel_1_1_mesh_plane.md#typedef-roottype)**  |
| typedef std::deque< [RootType](Classes/structmodel_1_1_mesh_plane.md#typedef-roottype) > | **[RootContainerType](Classes/structmodel_1_1_mesh_plane.md#typedef-rootcontainertype)**  |
| typedef std::set< Eigen::Matrix< double, dim, 1 >, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > > | **[UniquePointContainer](Classes/structmodel_1_1_mesh_plane.md#typedef-uniquepointcontainer)**  |

**Public Functions inherited from [model::MeshPlane< dim >](Classes/structmodel_1_1_mesh_plane.md)**

|                | Name           |
| -------------- | -------------- |
| [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > | **[getFaceBoundary](Classes/structmodel_1_1_mesh_plane.md#function-getfaceboundary)**(const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > & face) |
| void | **[checkPlaneIntersections](Classes/structmodel_1_1_mesh_plane.md#function-checkplaneintersections)**(const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & temp) |
| [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > | **[sortMeshIntersections](Classes/structmodel_1_1_mesh_plane.md#function-sortmeshintersections)**(const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & mshInt) const |
| | **[MeshPlane](Classes/structmodel_1_1_mesh_plane.md#function-meshplane)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh, const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & p, const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & n) |
| | **[MeshPlane](Classes/structmodel_1_1_mesh_plane.md#function-meshplane)**(const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > & mesh, const size_t & rID, const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & p, const [VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim) & n) |
| | **[MeshPlane](Classes/structmodel_1_1_mesh_plane.md#function-meshplane)**(const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > & face, const size_t & rID1, const size_t & rID2) |

**Public Attributes inherited from [model::MeshPlane< dim >](Classes/structmodel_1_1_mesh_plane.md)**

|                | Name           |
| -------------- | -------------- |
| const std::pair< int, int > | **[regionIDs](Classes/structmodel_1_1_mesh_plane.md#variable-regionids)**  |
| const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > | **[meshIntersections](Classes/structmodel_1_1_mesh_plane.md#variable-meshintersections)**  |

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

**Public Types inherited from [model::Plane< dim >](Classes/structmodel_1_1_plane.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_plane.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_plane.md#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_plane.md#typedef-matrixdim)**  |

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

Updated on 2026-07-21 at 18:47:52 +0000