---

![Diagram](images/structmodel_1_1_polyhedron_inclusion_edge_i_o__coll__graph.jpg)
title: model::PolyhedronInclusionEdgeIO

---

# model::PolyhedronInclusionEdgeIO






`#include <PolyhedronInclusionEdgeIO.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PolyhedronInclusionEdgeIO](structmodel_1_1_polyhedron_inclusion_edge_i_o#function-polyhedroninclusionedgeio)**(const size_t & inclusionID_in, const size_t & faceID_in, const size_t & sourceID_in, const size_t & sinkID_in) |
| | **[PolyhedronInclusionEdgeIO](structmodel_1_1_polyhedron_inclusion_edge_i_o#function-polyhedroninclusionedgeio)**() |
| | **[PolyhedronInclusionEdgeIO](structmodel_1_1_polyhedron_inclusion_edge_i_o#function-polyhedroninclusionedgeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[inclusionID](structmodel_1_1_polyhedron_inclusion_edge_i_o#variable-inclusionid)**  |
| size_t | **[faceID](structmodel_1_1_polyhedron_inclusion_edge_i_o#variable-faceid)**  |
| size_t | **[sourceID](structmodel_1_1_polyhedron_inclusion_edge_i_o#variable-sourceid)**  |
| size_t | **[sinkID](structmodel_1_1_polyhedron_inclusion_edge_i_o#variable-sinkid)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_polyhedron_inclusion_edge_i_o#friend-operator<<)**(T & os, const [PolyhedronInclusionEdgeIO](structmodel_1_1_polyhedron_inclusion_edge_i_o) & ds)  |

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

Updated on 2026-07-29 at 15:38:55 +0000
