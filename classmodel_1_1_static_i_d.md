---

![Diagram](images/classmodel_1_1_static_i_d__inherit__graph.jpg)
title: model::StaticID
summary: A class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 

---

# model::StaticID



[A](class_a) class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance.  [More...](#detailed-description)


`#include <StaticID.h>`

Inherited by [model::Loop< DislocationLoop< _dim > >](classmodel_1_1_loop), [model::LoopNode< DislocationLoopNode< dim > >](classmodel_1_1_loop_node), [model::NetworkLink< DislocationSegment< dim > >](classmodel_1_1_network_link), [model::NetworkNode< DislocationNode< dim > >](classmodel_1_1_network_node), [model::Loop< Derived >](classmodel_1_1_loop), [model::LoopNode< Derived >](classmodel_1_1_loop_node), [model::NetworkLink< Derived >](classmodel_1_1_network_link), [model::NetworkNode< Derived >](classmodel_1_1_network_node)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |

## Detailed Description

```cpp
template <typename Derived >
class model::StaticID;
```

[A](class_a) class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 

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

Updated on 2026-07-29 at 15:48:49 +0000
