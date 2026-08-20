---

![Diagram](images/structmodel_1_1_simplex_i_d__inherit__graph.jpg)
title: model::SimplexID

---

# model::SimplexID



 [More...](#detailed-description)


`#include <SimplexTraits.h>`

Inherits from std::array< size_t, nVertices >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef size_t | **[ScalarIDType](structmodel_1_1_simplex_i_d#typedef-scalaridtype)**  |
| typedef std::array< size_t, nVertices >::[size_type](structmodel_1_1_simplex_i_d#typedef-size-type) | **[size_type](structmodel_1_1_simplex_i_d#typedef-size-type)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplexID](structmodel_1_1_simplex_i_d#function-simplexid)**(const std::set< size_t > & set) |
| [ScalarIDType](structmodel_1_1_simplex_i_d#typedef-scalaridtype) & | **[operator()](structmodel_1_1_simplex_i_d#function-operator())**(const [size_type](structmodel_1_1_simplex_i_d#typedef-size-type) & k) |
| const [ScalarIDType](structmodel_1_1_simplex_i_d#typedef-scalaridtype) & | **[operator()](structmodel_1_1_simplex_i_d#function-operator())**(const [size_type](structmodel_1_1_simplex_i_d#typedef-size-type) & k) const |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_simplex_i_d#friend-operator<<)**(T & os, const [SimplexID](structmodel_1_1_simplex_i_d) & xID)  |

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

Updated on 2026-08-20 at 20:47:03 +0000
