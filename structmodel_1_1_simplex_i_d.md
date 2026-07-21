---
title: model::SimplexID

---

# model::SimplexID



 [More...](#detailed-description)


`#include <SimplexTraits.h>`

Inherits from std::array< size_t, nVertices >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef size_t | **[ScalarIDType](Classes/structmodel_1_1_simplex_i_d.md#typedef-scalaridtype)**  |
| typedef std::array< size_t, nVertices >::[size_type](Classes/structmodel_1_1_simplex_i_d.md#typedef-size-type) | **[size_type](Classes/structmodel_1_1_simplex_i_d.md#typedef-size-type)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplexID](Classes/structmodel_1_1_simplex_i_d.md#function-simplexid)**(const std::set< size_t > & set) |
| [ScalarIDType](Classes/structmodel_1_1_simplex_i_d.md#typedef-scalaridtype) & | **[operator()](Classes/structmodel_1_1_simplex_i_d.md#function-operator())**(const [size_type](Classes/structmodel_1_1_simplex_i_d.md#typedef-size-type) & k) |
| const [ScalarIDType](Classes/structmodel_1_1_simplex_i_d.md#typedef-scalaridtype) & | **[operator()](Classes/structmodel_1_1_simplex_i_d.md#function-operator())**(const [size_type](Classes/structmodel_1_1_simplex_i_d.md#typedef-size-type) & k) const |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_simplex_i_d.md#friend-operator<<)**(T & os, const [SimplexID](Classes/structmodel_1_1_simplex_i_d.md) & xID)  |

## Detailed Description

```cpp
template <short int nVertices>
struct model::SimplexID;
```

## Public Types Documentation

### typedef ScalarIDType

```cpp
typedef size_t model::SimplexID< nVertices >::ScalarIDType;
```


### typedef size_type

```cpp
typedef std::array<size_t,nVertices>::size_type model::SimplexID< nVertices >::size_type;
```


## Public Functions Documentation

### function SimplexID

```cpp
inline SimplexID(
    const std::set< size_t > & set
)
```


### function operator()

```cpp
inline ScalarIDType & operator()(
    const size_type & k
)
```


### function operator()

```cpp
inline const ScalarIDType & operator()(
    const size_type & k
) const
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const SimplexID & xID
);
```


-------------------------------

Updated on 2026-07-21 at 18:38:11 +0000