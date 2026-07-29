---

![Diagram](images/structmodel_1_1_periodic_glide_plane_factory__inherit__graph.jpg)
title: model::PeriodicGlidePlaneFactory

---

# model::PeriodicGlidePlaneFactory



 [More...](#detailed-description)


`#include <PeriodicGlidePlaneFactory.h>`

Inherits from [model::KeyConstructableWeakPtrFactory< PeriodicGlidePlaneFactory< dim >, PeriodicGlidePlane< dim > >](structmodel_1_1_key_constructable_weak_ptr_factory), std::map< ValueType::KeyType, const std::weak_ptr< ValueType >, std::less< typename ValueType::KeyType > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_glide_plane_factory#typedef-vectordim)**  |
| typedef [PeriodicGlidePlaneFactory](structmodel_1_1_periodic_glide_plane_factory)< dim > | **[PeriodicGlidePlaneFactoryType](structmodel_1_1_periodic_glide_plane_factory#typedef-periodicglideplanefactorytype)**  |
| typedef [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim > | **[PeriodicGlidePlaneType](structmodel_1_1_periodic_glide_plane_factory#typedef-periodicglideplanetype)**  |
| typedef [KeyConstructableWeakPtrFactory](structmodel_1_1_key_constructable_weak_ptr_factory)< [PeriodicGlidePlaneFactoryType](structmodel_1_1_periodic_glide_plane_factory#typedef-periodicglideplanefactorytype), [PeriodicGlidePlaneType](structmodel_1_1_periodic_glide_plane_factory#typedef-periodicglideplanetype) > | **[BaseType](structmodel_1_1_periodic_glide_plane_factory#typedef-basetype)**  |
| typedef [GlidePlane](structmodel_1_1_glide_plane)< dim > | **[GlidePlaneType](structmodel_1_1_periodic_glide_plane_factory#typedef-glideplanetype)**  |
| typedef [GlidePlaneType::KeyType](structmodel_1_1_glide_plane#typedef-keytype) | **[GlidePlaneKeyType](structmodel_1_1_periodic_glide_plane_factory#typedef-glideplanekeytype)**  |
| typedef std::shared_ptr< [PeriodicGlidePlaneType](structmodel_1_1_periodic_glide_plane_factory#typedef-periodicglideplanetype) > | **[PeriodicGlidePlaneSharedPtrType](structmodel_1_1_periodic_glide_plane_factory#typedef-periodicglideplanesharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicGlidePlaneFactory](structmodel_1_1_periodic_glide_plane_factory#function-periodicglideplanefactory)**(const [Polycrystal](classmodel_1_1_polycrystal)< dim > & poly_in, [GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim > & glidePlaneFactory_in) |
| [PeriodicGlidePlaneSharedPtrType](structmodel_1_1_periodic_glide_plane_factory#typedef-periodicglideplanesharedptrtype) | **[get](structmodel_1_1_periodic_glide_plane_factory#function-get)**(const [GlidePlaneKeyType](structmodel_1_1_periodic_glide_plane_factory#typedef-glideplanekeytype) & temp) |
| [BaseType](structmodel_1_1_periodic_glide_plane_factory#typedef-basetype) & | **[periodicGlidePlanes](structmodel_1_1_periodic_glide_plane_factory#function-periodicglideplanes)**() |
| const [BaseType](structmodel_1_1_periodic_glide_plane_factory#typedef-basetype) & | **[periodicGlidePlanes](structmodel_1_1_periodic_glide_plane_factory#function-periodicglideplanes)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Polycrystal](classmodel_1_1_polycrystal)< dim > & | **[poly](structmodel_1_1_periodic_glide_plane_factory#variable-poly)**  |
| [GlidePlaneFactory](structmodel_1_1_glide_plane_factory)< dim > & | **[glidePlaneFactory](structmodel_1_1_periodic_glide_plane_factory#variable-glideplanefactory)**  |

## Additional inherited members

**Public Types inherited from [model::KeyConstructableWeakPtrFactory< PeriodicGlidePlaneFactory< dim >, PeriodicGlidePlane< dim > >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::KeyConstructableWeakPtrFactory< PeriodicGlidePlaneFactory< dim >, PeriodicGlidePlane< dim > >](structmodel_1_1_key_constructable_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype) | **[getFromKey](structmodel_1_1_key_constructable_weak_ptr_factory#function-getfromkey)**(const [KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype) & key) |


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

Updated on 2026-07-29 at 15:38:56 +0000
