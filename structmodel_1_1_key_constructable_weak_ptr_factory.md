---
title: model::KeyConstructableWeakPtrFactory

---

# model::KeyConstructableWeakPtrFactory



 [More...](#detailed-description)


`#include <WeakPtrFactories.h>`

Inherits from std::map< ValueType::KeyType, const std::weak_ptr< ValueType >, std::less< typename ValueType::KeyType > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-sharedptrtype) | **[getFromKey](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#function-getfromkey)**(const [KeyType](Classes/structmodel_1_1_key_constructable_weak_ptr_factory.md#typedef-keytype) & key) |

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

Updated on 2026-07-28 at 15:02:38 +0000