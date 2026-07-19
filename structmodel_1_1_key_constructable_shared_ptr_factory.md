---
title: model::KeyConstructableSharedPtrFactory

---

# model::KeyConstructableSharedPtrFactory



 [More...](#detailed-description)


`#include <SharedPtrFactories.h>`

Inherits from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), std::map< ValueType::KeyType, const std::shared_ptr< ValueType >, ValueType::CompareType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md#typedef-keytype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md#typedef-sharedptrtype)**  |
| typedef std::map< [KeyType](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md#typedef-keytype), const [SharedPtrType](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md#typedef-sharedptrtype) > | **[MapType](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md#typedef-maptype)**  |
| typedef MapType::size_type | **[SizeType](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md#typedef-sizetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md#typedef-sharedptrtype) | **[get](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md#function-get)**(const [KeyType](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md#typedef-keytype) & key) |

## Additional inherited members

**Public Functions inherited from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)**

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](Classes/classmodel_1_1_c_r_t_p.md#function-crtp)**()<br>The default constructor.  |

**Protected Functions inherited from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**()<br>[A](Classes/class_a.md) reference to the derived object.  |
| Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**()<br>[A](Classes/class_a.md) pointer to the derived object.  |
| const Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**() const<br>[A](Classes/class_a.md) reference to the const derived object.  |
| const Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**() const<br>[A](Classes/class_a.md) pointer to the const derived object.  |


## Detailed Description

```cpp
template <typename Derived ,
typename ValueType >
struct model::KeyConstructableSharedPtrFactory;
```

## Public Types Documentation

### typedef KeyType

```cpp
typedef ValueType::KeyType model::KeyConstructableSharedPtrFactory< Derived, ValueType >::KeyType;
```


### typedef SharedPtrType

```cpp
typedef std::shared_ptr<ValueType> model::KeyConstructableSharedPtrFactory< Derived, ValueType >::SharedPtrType;
```


### typedef MapType

```cpp
typedef std::map<KeyType,const SharedPtrType> model::KeyConstructableSharedPtrFactory< Derived, ValueType >::MapType;
```


### typedef SizeType

```cpp
typedef MapType::size_type model::KeyConstructableSharedPtrFactory< Derived, ValueType >::SizeType;
```


## Public Functions Documentation

### function get

```cpp
inline SharedPtrType get(
    const KeyType & key
)
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000