---

![Diagram](images/structmodel_1_1_planar_mesh_face__inherit__graph.jpg)
title: model::PlanarMeshFace

---

# model::PlanarMeshFace



 [More...](#detailed-description)


`#include <PlanarMeshFace.h>`

Inherits from [model::StaticID< PlanarMeshFace< dim > >](classmodel_1_1_static_i_d), std::set< const Simplex< dim, dim-1 > * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_planar_mesh_face#typedef-vectordim)**  |
| typedef [Simplex](classmodel_1_1_simplex)< dim, dim-1 > | **[SimplexType](structmodel_1_1_planar_mesh_face#typedef-simplextype)**  |
| typedef std::set< const [SimplexType](structmodel_1_1_planar_mesh_face#typedef-simplextype) * > | **[SimplexContainerType](structmodel_1_1_planar_mesh_face#typedef-simplexcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PlanarMeshFace](structmodel_1_1_planar_mesh_face#function-planarmeshface)**(const [Simplex](classmodel_1_1_simplex)< dim, dim-1 > *const pS) |
| const std::set< const [Simplex](classmodel_1_1_simplex)< dim, dim-1 > * > & | **[internalSimplices](structmodel_1_1_planar_mesh_face#function-internalsimplices)**() const |
| const [std::vector](infinite_displacement_8m#function-vector)< const [Simplex](classmodel_1_1_simplex)< dim, 0 > * > & | **[convexHull](structmodel_1_1_planar_mesh_face#function-convexhull)**() const |
| void | **[finalize](structmodel_1_1_planar_mesh_face#function-finalize)**() |
| const [SimplexContainerType](structmodel_1_1_planar_mesh_face#typedef-simplexcontainertype) & | **[simplices](structmodel_1_1_planar_mesh_face#function-simplices)**() const |
| [SimplexContainerType](structmodel_1_1_planar_mesh_face#typedef-simplexcontainertype) & | **[simplices](structmodel_1_1_planar_mesh_face#function-simplices)**() |
| bool | **[isExternal](structmodel_1_1_planar_mesh_face#function-isexternal)**() const |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](structmodel_1_1_planar_mesh_face#function-outnormal)**() const |
| Eigen::Matrix< double, dim, 1 > | **[outNormal](structmodel_1_1_planar_mesh_face#function-outnormal)**(const int & k) const |
| const Eigen::Matrix< double, dim, 1 > & | **[center](structmodel_1_1_planar_mesh_face#function-center)**() const |
| [Plane](structmodel_1_1_plane)< dim > | **[asPlane](structmodel_1_1_planar_mesh_face#function-asplane)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::pair< int, int > | **[regionIDs](structmodel_1_1_planar_mesh_face#variable-regionids)**  |
| std::pair< [VectorDim](structmodel_1_1_planar_mesh_face#typedef-vectordim), const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > * > | **[periodicFacePair](structmodel_1_1_planar_mesh_face#variable-periodicfacepair)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< PlanarMeshFace< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PlanarMeshFace< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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


TodoThis function uses [ConvexHull](structmodel_1_1_convex_hull) and therefore will yield a wrong face boundary for non-convex faces. In order to support non-convex faces we need to have a structure with face edges. 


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

Updated on 2026-07-29 at 15:47:13 +0000
