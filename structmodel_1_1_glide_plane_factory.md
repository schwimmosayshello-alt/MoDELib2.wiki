---

![Diagram](images/structmodel_1_1_glide_plane_factory__inherit__graph.jpg)
title: model::GlidePlaneFactory

---

# model::GlidePlaneFactory



 [More...](#detailed-description)


`#include <GlidePlaneFactory.h>`

Inherits from [model::KeyConstructableWeakPtrFactory< GlidePlaneFactory< dim >, GlidePlane< dim > >](structmodel_1_1_key_constructable_weak_ptr_factory), std::map< std::pair< size_t, size_t >, PlanePlaneIntersection< dim > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim > | **[GlidePlaneFactoryType](structmodel_1_1_glide_plane_factory#typedef-glideplanefactorytype)**  |
| typedef [GlidePlane](structmodel_1_1_glide_plane)< dim > | **[GlidePlaneType](structmodel_1_1_glide_plane_factory#typedef-glideplanetype)**  |
| typedef [MeshPlane](structmodel_1_1_mesh_plane)< dim > | **[MeshPlaneType](structmodel_1_1_glide_plane_factory#typedef-meshplanetype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](structmodel_1_1_glide_plane_factory#typedef-vectordimd)**  |
| typedef [GlidePlaneType::GlidePlaneKeyType](structmodel_1_1_glide_plane#typedef-glideplanekeytype) | **[GlidePlaneKeyType](structmodel_1_1_glide_plane_factory#typedef-glideplanekeytype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim >, [GlidePlaneType](structmodel_1_1_glide_plane_factory#typedef-glideplanetype) > | **[GlidePlaneMapType](structmodel_1_1_glide_plane_factory#typedef-glideplanemaptype)**  |
| typedef std::shared_ptr< [GlidePlaneType](structmodel_1_1_glide_plane_factory#typedef-glideplanetype) > | **[GlidePlaneSharedPtrType](structmodel_1_1_glide_plane_factory#typedef-glideplanesharedptrtype)**  |
| typedef [PlanePlaneIntersection](structmodel_1_1_plane_plane_intersection)< dim > | **[PlanePlaneIntersectionType](structmodel_1_1_glide_plane_factory#typedef-planeplaneintersectiontype)**  |
| typedef std::map< std::pair< size_t, size_t >, [PlanePlaneIntersectionType](structmodel_1_1_glide_plane_factory#typedef-planeplaneintersectiontype) > | **[MeshPlaneIntersectionContainerType](structmodel_1_1_glide_plane_factory#typedef-meshplaneintersectioncontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GlidePlaneFactory](structmodel_1_1_glide_plane_factory#function-glideplanefactory)**(const [Polycrystal](classmodel_1_1_polycrystal)< dim > & poly_in) |
| [MeshPlaneIntersectionContainerType](structmodel_1_1_glide_plane_factory#typedef-meshplaneintersectioncontainertype) & | **[glidePlaneIntersections](structmodel_1_1_glide_plane_factory#function-glideplaneintersections)**() |
| const [MeshPlaneIntersectionContainerType](structmodel_1_1_glide_plane_factory#typedef-meshplaneintersectioncontainertype) & | **[glidePlaneIntersections](structmodel_1_1_glide_plane_factory#function-glideplaneintersections)**() const |
| const [PlanePlaneIntersectionType](structmodel_1_1_glide_plane_factory#typedef-planeplaneintersectiontype) & | **[glidePlaneIntersection](structmodel_1_1_glide_plane_factory#function-glideplaneintersection)**(const [MeshPlaneType](structmodel_1_1_glide_plane_factory#typedef-meshplanetype) *const p1, const [MeshPlaneType](structmodel_1_1_glide_plane_factory#typedef-meshplanetype) *const p2) |
| [GlidePlaneMapType](structmodel_1_1_glide_plane_factory#typedef-glideplanemaptype) & | **[glidePlanes](structmodel_1_1_glide_plane_factory#function-glideplanes)**() |
| const [GlidePlaneMapType](structmodel_1_1_glide_plane_factory#typedef-glideplanemaptype) & | **[glidePlanes](structmodel_1_1_glide_plane_factory#function-glideplanes)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Polycrystal](classmodel_1_1_polycrystal)< dim > & | **[poly](structmodel_1_1_glide_plane_factory#variable-poly)**  |

## Additional inherited members

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< GlidePlaneFactory< dim >, GlidePlane< dim > >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< GlidePlaneFactory< dim >, GlidePlane< dim > >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype) | **[getFromKey](structmodel_1_1_key_constructable_weak_ptr_factory#function-getfromkey)**(const [KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype) & key) |


## Detailed Description

```cpp
template <int dim>
struct model::GlidePlaneFactory;
```

## Public Types Documentation

### typedef GlidePlaneFactoryType

```cpp
typedef GlidePlaneFactory<dim> model::GlidePlaneFactory< dim >::GlidePlaneFactoryType;
```


### typedef GlidePlaneType

```cpp
typedef GlidePlane<dim> model::GlidePlaneFactory< dim >::GlidePlaneType;
```


### typedef MeshPlaneType

```cpp
typedef MeshPlane<dim> model::GlidePlaneFactory< dim >::MeshPlaneType;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::GlidePlaneFactory< dim >::VectorDimD;
```


### typedef GlidePlaneKeyType

```cpp
typedef GlidePlaneType::GlidePlaneKeyType model::GlidePlaneFactory< dim >::GlidePlaneKeyType;
```


### typedef GlidePlaneMapType

```cpp
typedef KeyConstructableWeakPtrFactory<GlidePlaneFactory<dim>,GlidePlaneType> model::GlidePlaneFactory< dim >::GlidePlaneMapType;
```


### typedef GlidePlaneSharedPtrType

```cpp
typedef std::shared_ptr<GlidePlaneType> model::GlidePlaneFactory< dim >::GlidePlaneSharedPtrType;
```


### typedef PlanePlaneIntersectionType

```cpp
typedef PlanePlaneIntersection<dim> model::GlidePlaneFactory< dim >::PlanePlaneIntersectionType;
```


### typedef MeshPlaneIntersectionContainerType

```cpp
typedef std::map<std::pair<size_t,size_t>,PlanePlaneIntersectionType> model::GlidePlaneFactory< dim >::MeshPlaneIntersectionContainerType;
```


## Public Functions Documentation

### function GlidePlaneFactory

```cpp
GlidePlaneFactory(
    const Polycrystal< dim > & poly_in
)
```


### function glidePlaneIntersections

```cpp
MeshPlaneIntersectionContainerType & glidePlaneIntersections()
```


### function glidePlaneIntersections

```cpp
const MeshPlaneIntersectionContainerType & glidePlaneIntersections() const
```


### function glidePlaneIntersection

```cpp
const PlanePlaneIntersectionType & glidePlaneIntersection(
    const MeshPlaneType *const p1,
    const MeshPlaneType *const p2
)
```


### function glidePlanes

```cpp
GlidePlaneMapType & glidePlanes()
```


### function glidePlanes

```cpp
const GlidePlaneMapType & glidePlanes() const
```


## Public Attributes Documentation

### variable poly

```cpp
const Polycrystal< dim > & poly;
```


-------------------------------

Updated on 2026-08-12 at 16:27:00 +0000
