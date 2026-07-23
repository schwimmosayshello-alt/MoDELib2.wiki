---
title: model::PeriodicGlidePlaneFactory

---

# model::PeriodicGlidePlaneFactory



 [More...](#detailed-description)


`#include <PeriodicGlidePlaneFactory.h>`

Inherits from [model::KeyConstructableWeakPtrFactory< PeriodicGlidePlaneFactory< dim >, PeriodicGlidePlane< dim > >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md), std::map< ValueType::KeyType, const std::weak_ptr< ValueType >, std::less< typename ValueType::KeyType > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-vectordim)**  |
| typedef [PeriodicGlidePlaneFactory](Classes/structmodel_1_1_periodic_glide_plane_factory.md)< dim > | **[PeriodicGlidePlaneFactoryType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-periodicglideplanefactorytype)**  |
| typedef [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim > | **[PeriodicGlidePlaneType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-periodicglideplanetype)**  |
| typedef [KeyConstructableWeakPtrFactory](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)< [PeriodicGlidePlaneFactoryType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-periodicglideplanefactorytype), [PeriodicGlidePlaneType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-periodicglideplanetype) > | **[BaseType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-basetype)**  |
| typedef [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > | **[GlidePlaneType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-glideplanetype)**  |
| typedef [GlidePlaneType::KeyType](Classes/structmodel_1_1_glide_plane.md#typedef-keytype) | **[GlidePlaneKeyType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-glideplanekeytype)**  |
| typedef std::shared_ptr< [PeriodicGlidePlaneType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-periodicglideplanetype) > | **[PeriodicGlidePlaneSharedPtrType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-periodicglideplanesharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicGlidePlaneFactory](Classes/structmodel_1_1_periodic_glide_plane_factory.md#function-periodicglideplanefactory)**(const [Polycrystal](Classes/classmodel_1_1_polycrystal.md)< dim > & poly_in, [GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim > & glidePlaneFactory_in) |
| [PeriodicGlidePlaneSharedPtrType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-periodicglideplanesharedptrtype) | **[get](Classes/structmodel_1_1_periodic_glide_plane_factory.md#function-get)**(const [GlidePlaneKeyType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-glideplanekeytype) & temp) |
| [BaseType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-basetype) & | **[periodicGlidePlanes](Classes/structmodel_1_1_periodic_glide_plane_factory.md#function-periodicglideplanes)**() |
| const [BaseType](Classes/structmodel_1_1_periodic_glide_plane_factory.md#typedef-basetype) & | **[periodicGlidePlanes](Classes/structmodel_1_1_periodic_glide_plane_factory.md#function-periodicglideplanes)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Polycrystal](Classes/classmodel_1_1_polycrystal.md)< dim > & | **[poly](Classes/structmodel_1_1_periodic_glide_plane_factory.md#variable-poly)**  |
| [GlidePlaneFactory](Classes/structmodel_1_1_glide_plane_factory.md)< dim > & | **[glidePlaneFactory](Classes/structmodel_1_1_periodic_glide_plane_factory.md#variable-glideplanefactory)**  |

## Additional inherited members

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< PeriodicGlidePlaneFactory< dim >, PeriodicGlidePlane< dim > >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicGlidePlaneFactory< dim >, PeriodicGlidePlane< dim > >](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype) | **[getFromKey](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#function-getfromkey)**(const [KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype) & key) |


## Detailed Description

```cpp
template <int dim>
struct model::PeriodicGlidePlaneFactory;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicGlidePlaneFactory< dim >::VectorDim;
```


### typedef PeriodicGlidePlaneFactoryType

```cpp
typedef PeriodicGlidePlaneFactory<dim> model::PeriodicGlidePlaneFactory< dim >::PeriodicGlidePlaneFactoryType;
```


### typedef PeriodicGlidePlaneType

```cpp
typedef PeriodicGlidePlane<dim> model::PeriodicGlidePlaneFactory< dim >::PeriodicGlidePlaneType;
```


### typedef BaseType

```cpp
typedef KeyConstructableWeakPtrFactory<PeriodicGlidePlaneFactoryType,PeriodicGlidePlaneType> model::PeriodicGlidePlaneFactory< dim >::BaseType;
```


### typedef GlidePlaneType

```cpp
typedef GlidePlane<dim> model::PeriodicGlidePlaneFactory< dim >::GlidePlaneType;
```


### typedef GlidePlaneKeyType

```cpp
typedef GlidePlaneType::KeyType model::PeriodicGlidePlaneFactory< dim >::GlidePlaneKeyType;
```


### typedef PeriodicGlidePlaneSharedPtrType

```cpp
typedef std::shared_ptr<PeriodicGlidePlaneType> model::PeriodicGlidePlaneFactory< dim >::PeriodicGlidePlaneSharedPtrType;
```


## Public Functions Documentation

### function PeriodicGlidePlaneFactory

```cpp
PeriodicGlidePlaneFactory(
    const Polycrystal< dim > & poly_in,
    GlidePlaneFactory< dim > & glidePlaneFactory_in
)
```


### function get

```cpp
PeriodicGlidePlaneSharedPtrType get(
    const GlidePlaneKeyType & temp
)
```


### function periodicGlidePlanes

```cpp
BaseType & periodicGlidePlanes()
```


### function periodicGlidePlanes

```cpp
const BaseType & periodicGlidePlanes() const
```


## Public Attributes Documentation

### variable poly

```cpp
const Polycrystal< dim > & poly;
```


### variable glidePlaneFactory

```cpp
GlidePlaneFactory< dim > & glidePlaneFactory;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000