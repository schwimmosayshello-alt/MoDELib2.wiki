---
title: model::PolyhedronInclusionNodeIO

---

# model::PolyhedronInclusionNodeIO



 [More...](#detailed-description)


`#include <PolyhedronInclusionNodeIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md#function-polyhedroninclusionnodeio)**(const size_t & nodeID_in, const [VectorDim](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md#typedef-vectordim) & P_in) |
| | **[PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md#function-polyhedroninclusionnodeio)**() |
| | **[PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md#function-polyhedroninclusionnodeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[nodeID](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md#variable-nodeid)**  |
| [VectorDim](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md#variable-p)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md#friend-operator<<)**(T & os, const [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim > & ds)  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::PolyhedronInclusionNodeIO;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PolyhedronInclusionNodeIO< dim >::VectorDim;
```


## Public Functions Documentation

### function PolyhedronInclusionNodeIO

```cpp
inline PolyhedronInclusionNodeIO(
    const size_t & nodeID_in,
    const VectorDim & P_in
)
```


### function PolyhedronInclusionNodeIO

```cpp
inline PolyhedronInclusionNodeIO()
```


### function PolyhedronInclusionNodeIO

```cpp
inline PolyhedronInclusionNodeIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable nodeID

```cpp
size_t nodeID;
```


### variable P

```cpp
VectorDim P;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const PolyhedronInclusionNodeIO< dim > & ds
);
```


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000