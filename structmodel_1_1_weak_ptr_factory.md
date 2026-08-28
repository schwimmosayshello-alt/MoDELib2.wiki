---

![Diagram](images/structmodel_1_1_weak_ptr_factory__inherit__graph.jpg)
title: model::WeakPtrFactory

---

# model::WeakPtrFactory



 [More...](#detailed-description)


`#include <WeakPtrFactories.h>`

Inherits from std::map< ValueType::KeyType, const std::weak_ptr< ValueType > >

Inherited by [model::LoopNetwork< DislocationNetwork< dim > >](classmodel_1_1_loop_network), [model::LoopNetwork< DislocationNetwork< dim > >](classmodel_1_1_loop_network), [model::LoopNetwork< DislocationNetwork< dim > >](classmodel_1_1_loop_network), [model::LoopNetwork< DislocationNetwork< dim > >](classmodel_1_1_loop_network)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[create](structmodel_1_1_weak_ptr_factory#function-create)**(const Args &... args) |
| [SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[get](structmodel_1_1_weak_ptr_factory#function-get)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| const ValueType & | **[getRef](structmodel_1_1_weak_ptr_factory#function-getref)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[clone](structmodel_1_1_weak_ptr_factory#function-clone)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key, const Args &... args) |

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

Updated on 2026-08-28 at 15:30:38 +0000
