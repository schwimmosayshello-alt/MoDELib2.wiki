---
title: model::StaticID
summary: A class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 

---

# model::StaticID



[A](Classes/class_a.md) class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance.  [More...](#detailed-description)


`#include <StaticID.h>`

Inherited by [model::Loop< DislocationLoop< _dim > >](Classes/classmodel_1_1_loop.md), [model::LoopNode< DislocationLoopNode< dim > >](Classes/classmodel_1_1_loop_node.md), [model::NetworkLink< DislocationSegment< dim > >](Classes/classmodel_1_1_network_link.md), [model::NetworkNode< DislocationNode< dim > >](Classes/classmodel_1_1_network_node.md), [model::Loop< Derived >](Classes/classmodel_1_1_loop.md), [model::LoopNode< Derived >](Classes/classmodel_1_1_loop_node.md), [model::NetworkLink< Derived >](Classes/classmodel_1_1_network_link.md), [model::NetworkNode< Derived >](Classes/classmodel_1_1_network_node.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |

## Detailed Description

```cpp
template <typename Derived >
class model::StaticID;
```

[A](Classes/class_a.md) class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 

Example: ```cpp

```

_Filename: test/test_StaticID/main.cpp_

 Output: ```txt

```

_Filename: test/test_StaticID/output.txt_

## Public Functions Documentation

### function StaticID

```cpp
inline StaticID()
```


### function StaticID

```cpp
inline StaticID(
    const StaticID & 
)
```


### function nextID

```cpp
static inline size_t nextID()
```


### function get_count

```cpp
static inline size_t & get_count()
```


### function set_count

```cpp
static inline void set_count(
    const size_t & newCount
)
```


### function force_count

```cpp
static inline void force_count(
    const size_t & newCount
)
```


### function set_increment

```cpp
static inline void set_increment(
    const size_t & newIncrement
)
```


## Public Attributes Documentation

### variable sID

```cpp
const size_t sID;
```

The static ID of this. 

-------------------------------

Updated on 2026-07-21 at 18:47:52 +0000