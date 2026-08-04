---

![Diagram](images/structmodel_1_1_key_constructable_weak_ptr_factory__inherit__graph.jpg)
title: model::KeyConstructableWeakPtrFactory

---

# model::KeyConstructableWeakPtrFactory



 [More...](#detailed-description)


`#include <WeakPtrFactories.h>`

Inherits from std::map< ValueType::KeyType, const std::weak_ptr< ValueType >, std::less< typename ValueType::KeyType > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-sharedptrtype) | **[getFromKey](structmodel_1_1_key_constructable_weak_ptr_factory#function-getfromkey)**(const [KeyType](structmodel_1_1_key_constructable_weak_ptr_factory#typedef-keytype) & key) |

## Detailed Description

```cpp
template <typename Derived ,
typename ValueType ,
typename CompareType  =std::less<typename  ValueType::KeyType>>
struct model::KeyConstructableWeakPtrFactory;
```

## Public Types Documentation

### typedef KeyType

```cpp
typedef ValueType::KeyType model::KeyConstructableWeakPtrFactory< Derived, ValueType, CompareType >::KeyType;
```


### typedef WeakPtrType

```cpp
typedef std::weak_ptr<ValueType> model::KeyConstructableWeakPtrFactory< Derived, ValueType, CompareType >::WeakPtrType;
```


### typedef SharedPtrType

```cpp
typedef std::shared_ptr<ValueType> model::KeyConstructableWeakPtrFactory< Derived, ValueType, CompareType >::SharedPtrType;
```


## Public Functions Documentation

### function getFromKey

```cpp
inline SharedPtrType getFromKey(
    const KeyType & key
)
```


-------------------------------

Updated on 2026-08-04 at 20:05:21 +0000
