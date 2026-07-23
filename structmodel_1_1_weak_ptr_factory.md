---
title: model::WeakPtrFactory

---

# model::WeakPtrFactory



 [More...](#detailed-description)


`#include <WeakPtrFactories.h>`

Inherits from std::map< ValueType::KeyType, const std::weak_ptr< ValueType > >

Inherited by [model::LoopNetwork< DislocationNetwork< dim > >](Classes/classmodel_1_1_loop_network.md), [model::LoopNetwork< DislocationNetwork< dim > >](Classes/classmodel_1_1_loop_network.md), [model::LoopNetwork< DislocationNetwork< dim > >](Classes/classmodel_1_1_loop_network.md), [model::LoopNetwork< DislocationNetwork< dim > >](Classes/classmodel_1_1_loop_network.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[create](Classes/structmodel_1_1_weak_ptr_factory.md#function-create)**(const Args &... args) |
| [SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[get](Classes/structmodel_1_1_weak_ptr_factory.md#function-get)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| const ValueType & | **[getRef](Classes/structmodel_1_1_weak_ptr_factory.md#function-getref)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[clone](Classes/structmodel_1_1_weak_ptr_factory.md#function-clone)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key, const Args &... args) |

## Detailed Description

```cpp
template <typename Derived ,
typename ValueType ,
typename CompareType  =std::less<typename  ValueType::KeyType>>
struct model::WeakPtrFactory;
```

## Public Types Documentation

### typedef KeyType

```cpp
typedef ValueType::KeyType model::WeakPtrFactory< Derived, ValueType, CompareType >::KeyType;
```


### typedef WeakPtrType

```cpp
typedef std::weak_ptr<ValueType> model::WeakPtrFactory< Derived, ValueType, CompareType >::WeakPtrType;
```


### typedef SharedPtrType

```cpp
typedef std::shared_ptr<ValueType> model::WeakPtrFactory< Derived, ValueType, CompareType >::SharedPtrType;
```


## Public Functions Documentation

### function create

```cpp
template <typename... Args>
inline SharedPtrType create(
    const Args &... args
)
```


### function get

```cpp
inline SharedPtrType get(
    const KeyType & key
) const
```


### function getRef

```cpp
inline const ValueType & getRef(
    const KeyType & key
) const
```


### function clone

```cpp
template <typename... Args>
inline SharedPtrType clone(
    const KeyType & key,
    const Args &... args
)
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000