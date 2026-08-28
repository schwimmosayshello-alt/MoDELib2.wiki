---

![Diagram](images/structmodel_1_1_glide_plane__inherit__graph.jpg)
title: model::GlidePlane

---

# model::GlidePlane



 [More...](#detailed-description)


`#include <GlidePlane.h>`

Inherits from [model::LatticePlane](structmodel_1_1_lattice_plane), [model::MeshPlane< dim >](structmodel_1_1_mesh_plane), [model::StaticID< MeshPlane< dim > >](classmodel_1_1_static_i_d), [model::Plane< dim >](structmodel_1_1_plane)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [GlidePlane](structmodel_1_1_glide_plane)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[GlidePlaneType](structmodel_1_1_glide_plane#typedef-glideplanetype)**  |
| typedef [GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[GlidePlaneFactoryType](structmodel_1_1_glide_plane#typedef-glideplanefactorytype)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_lattice_plane#variable-dim), 1 > | **[VectorDim](structmodel_1_1_glide_plane#typedef-vectordim)**  |
| typedef [GlidePlaneKey](namespacemodel#using-glideplanekey)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[KeyType](structmodel_1_1_glide_plane#typedef-keytype)**  |
| typedef [KeyType](structmodel_1_1_glide_plane#typedef-keytype) | **[GlidePlaneKeyType](structmodel_1_1_glide_plane#typedef-glideplanekeytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GlidePlane](structmodel_1_1_glide_plane#function-glideplane)**(const [GlidePlaneFactoryType](structmodel_1_1_glide_plane#typedef-glideplanefactorytype) *const gpF, const [GlidePlaneKeyType](structmodel_1_1_glide_plane#typedef-glideplanekeytype) & key_in) |
| | **[GlidePlane](structmodel_1_1_glide_plane#function-glideplane)**(const [GlidePlane](structmodel_1_1_glide_plane)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & other) =delete |
| | **[~GlidePlane](structmodel_1_1_glide_plane#function-~glideplane)**() |
| std::set< std::shared_ptr< [SlipSystem](structmodel_1_1_slip_system) > > | **[slipSystems](structmodel_1_1_glide_plane#function-slipsystems)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseGlidePlane](structmodel_1_1_glide_plane#variable-verboseglideplane)**  |
| const [GlidePlaneFactoryType](structmodel_1_1_glide_plane#typedef-glideplanefactorytype) & | **[glidePlaneFactory](structmodel_1_1_glide_plane#variable-glideplanefactory)**  |
| const [Grain](classmodel_1_1_grain)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & | **[grain](structmodel_1_1_glide_plane#variable-grain)**  |
| const [GlidePlaneKeyType](structmodel_1_1_glide_plane#typedef-glideplanekeytype) | **[key](structmodel_1_1_glide_plane#variable-key)**  |

## Additional inherited members

**Public Types inherited from [model::LatticePlane](structmodel_1_1_lattice_plane)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_lattice_plane#variable-dim), 1 > | **[VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[LatticeVectorType](structmodel_1_1_lattice_plane#typedef-latticevectortype)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_lattice_plane#variable-dim), 1 > | **[VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[LatticeVectorType](structmodel_1_1_lattice_plane#typedef-latticevectortype)**  |

**Public Functions inherited from [model::LatticePlane](structmodel_1_1_lattice_plane)**

|                | Name           |
| -------------- | -------------- |
| std::pair< bool, long int > | **[computeHeight](structmodel_1_1_lattice_plane#function-computeheight)**(const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r, const [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) & P) |
| std::pair< bool, long int > | **[computeHeight](structmodel_1_1_lattice_plane#function-computeheight)**(const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r, const [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & L) |
| std::pair< bool, long int > | **[computeHeight](structmodel_1_1_lattice_plane#function-computeheight)**(const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r, const [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) & P) |
| std::pair< bool, long int > | **[computeHeight](structmodel_1_1_lattice_plane#function-computeheight)**(const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r, const [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & L) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & L, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const long int & hin, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) | **[planeOrigin](structmodel_1_1_lattice_plane#function-planeorigin)**() const |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & L, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const long int & hin, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) | **[planeOrigin](structmodel_1_1_lattice_plane#function-planeorigin)**() const |

**Public Attributes inherited from [model::LatticePlane](structmodel_1_1_lattice_plane)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_lattice_plane#variable-dim)**  |
| const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[n](structmodel_1_1_lattice_plane#variable-n)**  |
| const [LatticePlaneKey](structmodel_1_1_lattice_plane_key)< [dim](structmodel_1_1_lattice_plane#variable-dim) >::LongIntType | **[planeIndex](structmodel_1_1_lattice_plane#variable-planeindex)**  |

**Public Types inherited from [model::MeshPlane< dim >](structmodel_1_1_mesh_plane)**

|                | Name           |
| -------------- | -------------- |
| typedef std::array< long int, dim+3 > | **[MeshPlaneKeyType](structmodel_1_1_mesh_plane#typedef-meshplanekeytype)**  |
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

Updated on 2026-08-28 at 15:30:37 +0000
