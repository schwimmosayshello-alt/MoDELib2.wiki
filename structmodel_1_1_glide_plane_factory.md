---
title: model::GlidePlaneFactory

---

# model::GlidePlaneFactory



 [More...](#detailed-description)


`#include <GlidePlaneFactory.h>`

Inherits from [model::KeyConstructableWeakPtrFactory< GlidePlaneFactory< dim >, GlidePlane< dim > >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md), std::map< std::pair< size_t, size_t >, PlanePlaneIntersection< dim > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim > | **[GlidePlaneFactoryType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-glideplanefactorytype)**  |
| typedef [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > | **[GlidePlaneType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-glideplanetype)**  |
| typedef [MeshPlane](Classes/structmodel_1_1_mesh_plane.md)< dim > | **[MeshPlaneType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-meshplanetype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDimD](Classes/structmodel_1_1_glide_plane_factory.md#typedef-vectordimd)**  |
| typedef [GlidePlaneType::GlidePlaneKeyType](Classes/structmodel_1_1_glide_plane.md#typedef-glideplanekeytype) | **[GlidePlaneKeyType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-glideplanekeytype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim >, [GlidePlaneType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-glideplanetype) > | **[GlidePlaneMapType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-glideplanemaptype)**  |
| typedef std::shared_ptr< [GlidePlaneType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-glideplanetype) > | **[GlidePlaneSharedPtrType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-glideplanesharedptrtype)**  |
| typedef [PlanePlaneIntersection](Classes/structmodel_1_1_plane_plane_intersection.md)< dim > | **[PlanePlaneIntersectionType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-planeplaneintersectiontype)**  |
| typedef std::map< std::pair< size_t, size_t >, [PlanePlaneIntersectionType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-planeplaneintersectiontype) > | **[MeshPlaneIntersectionContainerType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-meshplaneintersectioncontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md#function-glideplanefactory)**(const [Polycrystal](Classes/classmodel_1_1_polycrystal.md)< dim > & poly_in) |
| [MeshPlaneIntersectionContainerType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-meshplaneintersectioncontainertype) & | **[glidePlaneIntersections](Classes/structmodel_1_1_glide_plane_factory.md#function-glideplaneintersections)**() |
| const [MeshPlaneIntersectionContainerType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-meshplaneintersectioncontainertype) & | **[glidePlaneIntersections](Classes/structmodel_1_1_glide_plane_factory.md#function-glideplaneintersections)**() const |
| const [PlanePlaneIntersectionType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-planeplaneintersectiontype) & | **[glidePlaneIntersection](Classes/structmodel_1_1_glide_plane_factory.md#function-glideplaneintersection)**(const [MeshPlaneType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-meshplanetype) *const p1, const [MeshPlaneType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-meshplanetype) *const p2) |
| [GlidePlaneMapType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-glideplanemaptype) & | **[glidePlanes](Classes/structmodel_1_1_glide_plane_factory.md#function-glideplanes)**() |
| const [GlidePlaneMapType](Classes/structmodel_1_1_glide_plane_factory.md#typedef-glideplanemaptype) & | **[glidePlanes](Classes/structmodel_1_1_glide_plane_factory.md#function-glideplanes)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Polycrystal](Classes/classmodel_1_1_polycrystal.md)< dim > & | **[poly](Classes/structmodel_1_1_glide_plane_factory.md#variable-poly)**  |

## Additional inherited members

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< GlidePlaneFactory< dim >, GlidePlane< dim > >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< GlidePlaneFactory< dim >, GlidePlane< dim > >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype) | **[getFromKey](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#function-getfromkey)**(const [KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype) & key) |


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

Updated on 2026-07-23 at 17:38:50 +0000