---
title: model::PlanarMeshFace

---

# model::PlanarMeshFace



 [More...](#detailed-description)


`#include <PlanarMeshFace.h>`

Inherits from [model::StaticID< PlanarMeshFace< dim > >](Classes/classmodel_1_1_static_i_d.md), std::set< const Simplex< dim, dim-1 > * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_planar_mesh_face.md#typedef-vectordim)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim-1 > | **[SimplexType](Classes/structmodel_1_1_planar_mesh_face.md#typedef-simplextype)**  |
| typedef std::set< const [SimplexType](Classes/structmodel_1_1_planar_mesh_face.md#typedef-simplextype) * > | **[SimplexContainerType](Classes/structmodel_1_1_planar_mesh_face.md#typedef-simplexcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md#function-planarmeshface)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim-1 > *const pS) |
| const std::set< const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim-1 > * > & | **[internalSimplices](Classes/structmodel_1_1_planar_mesh_face.md#function-internalsimplices)**() const |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, 0 > * > & | **[convexHull](Classes/structmodel_1_1_planar_mesh_face.md#function-convexhull)**() const |
| void | **[finalize](Classes/structmodel_1_1_planar_mesh_face.md#function-finalize)**() |
| const [SimplexContainerType](Classes/structmodel_1_1_planar_mesh_face.md#typedef-simplexcontainertype) & | **[simplices](Classes/structmodel_1_1_planar_mesh_face.md#function-simplices)**() const |
| [SimplexContainerType](Classes/structmodel_1_1_planar_mesh_face.md#typedef-simplexcontainertype) & | **[simplices](Classes/structmodel_1_1_planar_mesh_face.md#function-simplices)**() |
| bool | **[isExternal](Classes/structmodel_1_1_planar_mesh_face.md#function-isexternal)**() const |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](Classes/structmodel_1_1_planar_mesh_face.md#function-outnormal)**() const |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](Classes/structmodel_1_1_planar_mesh_face.md#function-outnormal)**(const int & k) const |
| const Eigen::Matrix< double, dim, 1 > & | **[center](Classes/structmodel_1_1_planar_mesh_face.md#function-center)**() const |
| [Plane](Classes/structmodel_1_1_plane.md)< dim > | **[asPlane](Classes/structmodel_1_1_planar_mesh_face.md#function-asplane)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::pair< int, int > | **[regionIDs](Classes/structmodel_1_1_planar_mesh_face.md#variable-regionids)**  |
| std::pair< [VectorDim](Classes/structmodel_1_1_planar_mesh_face.md#typedef-vectordim), const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > * > | **[periodicFacePair](Classes/structmodel_1_1_planar_mesh_face.md#variable-periodicfacepair)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< PlanarMeshFace< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PlanarMeshFace< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Detailed Description

```cpp
template <int dim>
struct model::PlanarMeshFace;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PlanarMeshFace< dim >::VectorDim;
```


### typedef SimplexType

```cpp
typedef Simplex<dim,dim-1> model::PlanarMeshFace< dim >::SimplexType;
```


### typedef SimplexContainerType

```cpp
typedef std::set<const SimplexType*> model::PlanarMeshFace< dim >::SimplexContainerType;
```


## Public Functions Documentation

### function PlanarMeshFace

```cpp
PlanarMeshFace(
    const Simplex< dim, dim-1 > *const pS
)
```


### function internalSimplices

```cpp
const std::set< const Simplex< dim, dim-1 > * > & internalSimplices() const
```


### function convexHull

```cpp
const std::vector< const Simplex< dim, 0 > * > & convexHull() const
```


### function finalize

```cpp
void finalize()
```


TodoThis function uses [ConvexHull](Classes/structmodel_1_1_convex_hull.md) and therefore will yield a wrong face boundary for non-convex faces. In order to support non-convex faces we need to have a structure with face edges. 


### function simplices

```cpp
const SimplexContainerType & simplices() const
```


### function simplices

```cpp
SimplexContainerType & simplices()
```


### function isExternal

```cpp
bool isExternal() const
```


### function outNormal

```cpp
Eigen::Matrix< double, dim, 1 > outNormal() const
```


### function outNormal

```cpp
Eigen::Matrix< double, dim, 1 > outNormal(
    const int & k
) const
```


### function center

```cpp
const Eigen::Matrix< double, dim, 1 > & center() const
```


### function asPlane

```cpp
Plane< dim > asPlane() const
```


## Public Attributes Documentation

### variable regionIDs

```cpp
const std::pair< int, int > regionIDs;
```


### variable periodicFacePair

```cpp
std::pair< VectorDim, const PlanarMeshFace< dim > * > periodicFacePair;
```


-------------------------------

Updated on 2026-07-21 at 18:38:11 +0000