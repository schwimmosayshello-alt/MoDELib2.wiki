---
title: model::PolyhedronInclusionEdgeIO

---

# model::PolyhedronInclusionEdgeIO






`#include <PolyhedronInclusionEdgeIO.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PolyhedronInclusionEdgeIO](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md#function-polyhedroninclusionedgeio)**(const size_t & inclusionID_in, const size_t & faceID_in, const size_t & sourceID_in, const size_t & sinkID_in) |
| | **[PolyhedronInclusionEdgeIO](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md#function-polyhedroninclusionedgeio)**() |
| | **[PolyhedronInclusionEdgeIO](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md#function-polyhedroninclusionedgeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[inclusionID](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md#variable-inclusionid)**  |
| size_t | **[faceID](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md#variable-faceid)**  |
| size_t | **[sourceID](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md#variable-sourceid)**  |
| size_t | **[sinkID](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md#variable-sinkid)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md#friend-operator<<)**(T & os, const [PolyhedronInclusionEdgeIO](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md) & ds)  |

## Public Functions Documentation

### function PolyhedronInclusionEdgeIO

```cpp
inline PolyhedronInclusionEdgeIO(
    const size_t & inclusionID_in,
    const size_t & faceID_in,
    const size_t & sourceID_in,
    const size_t & sinkID_in
)
```


### function PolyhedronInclusionEdgeIO

```cpp
inline PolyhedronInclusionEdgeIO()
```


### function PolyhedronInclusionEdgeIO

```cpp
inline PolyhedronInclusionEdgeIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable inclusionID

```cpp
size_t inclusionID;
```


### variable faceID

```cpp
size_t faceID;
```


### variable sourceID

```cpp
size_t sourceID;
```


### variable sinkID

```cpp
size_t sinkID;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const PolyhedronInclusionEdgeIO & ds
);
```


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000