---
title: model::GlidePlane

---

# model::GlidePlane



 [More...](#detailed-description)


`#include <GlidePlane.h>`

Inherits from [model::LatticePlane](Classes/structmodel_1_1_lattice_plane.md), [model::MeshPlane< dim >](Classes/structmodel_1_1_mesh_plane.md), [model::StaticID< MeshPlane< dim > >](Classes/classmodel_1_1_static_i_d.md), [model::Plane< dim >](Classes/structmodel_1_1_plane.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[GlidePlaneType](Classes/structmodel_1_1_glide_plane.md#typedef-glideplanetype)**  |
| typedef [GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[GlidePlaneFactoryType](Classes/structmodel_1_1_glide_plane.md#typedef-glideplanefactorytype)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim), 1 > | **[VectorDim](Classes/structmodel_1_1_glide_plane.md#typedef-vectordim)**  |
| typedef [GlidePlaneKey](Namespaces/namespacemodel.md#using-glideplanekey)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[KeyType](Classes/structmodel_1_1_glide_plane.md#typedef-keytype)**  |
| typedef [KeyType](Classes/structmodel_1_1_glide_plane.md#typedef-keytype) | **[GlidePlaneKeyType](Classes/structmodel_1_1_glide_plane.md#typedef-glideplanekeytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GlidePlane](Classes/structmodel_1_1_glide_plane.md#function-glideplane)**(const [GlidePlaneFactoryType](Classes/structmodel_1_1_glide_plane.md#typedef-glideplanefactorytype) *const gpF, const [GlidePlaneKeyType](Classes/structmodel_1_1_glide_plane.md#typedef-glideplanekeytype) & key_in) |
| | **[GlidePlane](Classes/structmodel_1_1_glide_plane.md#function-glideplane)**(const [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & other) =delete |
| | **[~GlidePlane](Classes/structmodel_1_1_glide_plane.md#function-~glideplane)**() |
| std::set< std::shared_ptr< [SlipSystem](Classes/structmodel_1_1_slip_system.md) > > | **[slipSystems](Classes/structmodel_1_1_glide_plane.md#function-slipsystems)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseGlidePlane](Classes/structmodel_1_1_glide_plane.md#variable-verboseglideplane)**  |
| const [GlidePlaneFactoryType](Classes/structmodel_1_1_glide_plane.md#typedef-glideplanefactorytype) & | **[glidePlaneFactory](Classes/structmodel_1_1_glide_plane.md#variable-glideplanefactory)**  |
| const [Grain](Classes/classmodel_1_1_grain.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & | **[grain](Classes/structmodel_1_1_glide_plane.md#variable-grain)**  |
| const [GlidePlaneKeyType](Classes/structmodel_1_1_glide_plane.md#typedef-glideplanekeytype) | **[key](Classes/structmodel_1_1_glide_plane.md#variable-key)**  |

## Additional inherited members

**Public Types inherited from [model::LatticePlane](Classes/structmodel_1_1_lattice_plane.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim), 1 > | **[VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[LatticeVectorType](Classes/structmodel_1_1_lattice_plane.md#typedef-latticevectortype)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim), 1 > | **[VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[LatticeVectorType](Classes/structmodel_1_1_lattice_plane.md#typedef-latticevectortype)**  |

**Public Functions inherited from [model::LatticePlane](Classes/structmodel_1_1_lattice_plane.md)**

|                | Name           |
| -------------- | -------------- |
| std::pair< bool, long int > | **[computeHeight](Classes/structmodel_1_1_lattice_plane.md#function-computeheight)**(const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r, const [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) & P) |
| std::pair< bool, long int > | **[computeHeight](Classes/structmodel_1_1_lattice_plane.md#function-computeheight)**(const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r, const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & L) |
| std::pair< bool, long int > | **[computeHeight](Classes/structmodel_1_1_lattice_plane.md#function-computeheight)**(const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r, const [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) & P) |
| std::pair< bool, long int > | **[computeHeight](Classes/structmodel_1_1_lattice_plane.md#function-computeheight)**(const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r, const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & L) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & L, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const long int & hin, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) | **[planeOrigin](Classes/structmodel_1_1_lattice_plane.md#function-planeorigin)**() const |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & L, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const long int & hin, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) | **[planeOrigin](Classes/structmodel_1_1_lattice_plane.md#function-planeorigin)**() const |

**Public Attributes inherited from [model::LatticePlane](Classes/structmodel_1_1_lattice_plane.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim)**  |
| const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[n](Classes/structmodel_1_1_lattice_plane.md#variable-n)**  |
| const [LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) >::LongIntType | **[planeIndex](Classes/structmodel_1_1_lattice_plane.md#variable-planeindex)**  |

**Public Types inherited from [model::MeshPlane< dim >](Classes/structmodel_1_1_mesh_plane.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::array< long int, dim+3 > | **[MeshPlaneKeyType](Classes/structmodel_1_1_mesh_plane.md#typedef-meshplanekeytype)**  |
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
struct model::GlidePlane;
```

## Public Types Documentation

### typedef GlidePlaneType

```cpp
typedef GlidePlane<dim> model::GlidePlane< dim >::GlidePlaneType;
```


### typedef GlidePlaneFactoryType

```cpp
typedef GlidePlaneFactory<dim> model::GlidePlane< dim >::GlidePlaneFactoryType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::GlidePlane< dim >::VectorDim;
```


### typedef KeyType

```cpp
typedef GlidePlaneKey<dim> model::GlidePlane< dim >::KeyType;
```


### typedef GlidePlaneKeyType

```cpp
typedef KeyType model::GlidePlane< dim >::GlidePlaneKeyType;
```


## Public Functions Documentation

### function GlidePlane

```cpp
GlidePlane(
    const GlidePlaneFactoryType *const gpF,
    const GlidePlaneKeyType & key_in
)
```


### function GlidePlane

```cpp
GlidePlane(
    const GlidePlane< dim > & other
) =delete
```


### function ~GlidePlane

```cpp
~GlidePlane()
```


### function slipSystems

```cpp
std::set< std::shared_ptr< SlipSystem > > slipSystems() const
```


## Public Attributes Documentation

### variable verboseGlidePlane

```cpp
static int verboseGlidePlane =0;
```


### variable glidePlaneFactory

```cpp
const GlidePlaneFactoryType & glidePlaneFactory;
```


### variable grain

```cpp
const Grain< dim > & grain;
```


### variable key

```cpp
const GlidePlaneKeyType key;
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000