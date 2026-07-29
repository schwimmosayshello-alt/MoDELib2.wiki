---

![Diagram](images/structmodel_1_1_key_constructable_shared_ptr_factory__inherit__graph.jpg)
title: model::KeyConstructableSharedPtrFactory

---

# model::KeyConstructableSharedPtrFactory



 [More...](#detailed-description)


`#include <SharedPtrFactories.h>`

Inherits from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), std::map< ValueType::KeyType, const std::shared_ptr< ValueType >, ValueType::CompareType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_key_constructable_shared_ptr_factory#typedef-keytype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_key_constructable_shared_ptr_factory#typedef-sharedptrtype)**  |
| typedef std::map< [KeyType](structmodel_1_1_key_constructable_shared_ptr_factory#typedef-keytype), const [SharedPtrType](structmodel_1_1_key_constructable_shared_ptr_factory#typedef-sharedptrtype) > | **[MapType](structmodel_1_1_key_constructable_shared_ptr_factory#typedef-maptype)**  |
| typedef MapType::size_type | **[SizeType](structmodel_1_1_key_constructable_shared_ptr_factory#typedef-sizetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SharedPtrType](structmodel_1_1_key_constructable_shared_ptr_factory#typedef-sharedptrtype) | **[get](structmodel_1_1_key_constructable_shared_ptr_factory#function-get)**(const [KeyType](structmodel_1_1_key_constructable_shared_ptr_factory#typedef-keytype) & key) |

## Additional inherited members

**Public Functions inherited from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)**

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](classmodel_1_1_c_r_t_p#function-crtp)**()<br>The default constructor.  |

**Protected Functions inherited from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**()<br>[A](class_a) reference to the derived object.  |
| Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**()<br>[A](class_a) pointer to the derived object.  |
| const Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**() const<br>[A](class_a) reference to the const derived object.  |
| const Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**() const<br>[A](class_a) pointer to the const derived object.  |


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

Updated on 2026-07-29 at 15:48:49 +0000
