---

![Diagram](images/structmodel_1_1_polyhedron_inclusion_node_i_o__coll__graph.jpg)
title: model::PolyhedronInclusionNodeIO

---

# model::PolyhedronInclusionNodeIO



 [More...](#detailed-description)


`#include <PolyhedronInclusionNodeIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_polyhedron_inclusion_node_i_o#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PolyhedronInclusionNodeIO](structmodel_1_1_polyhedron_inclusion_node_i_o#function-polyhedroninclusionnodeio)**(const size_t & nodeID_in, const [VectorDim](structmodel_1_1_polyhedron_inclusion_node_i_o#typedef-vectordim) & P_in) |
| | **[PolyhedronInclusionNodeIO](structmodel_1_1_polyhedron_inclusion_node_i_o#function-polyhedroninclusionnodeio)**() |
| | **[PolyhedronInclusionNodeIO](structmodel_1_1_polyhedron_inclusion_node_i_o#function-polyhedroninclusionnodeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[nodeID](structmodel_1_1_polyhedron_inclusion_node_i_o#variable-nodeid)**  |
| [VectorDim](structmodel_1_1_polyhedron_inclusion_node_i_o#typedef-vectordim) | **[P](structmodel_1_1_polyhedron_inclusion_node_i_o#variable-p)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_polyhedron_inclusion_node_i_o#friend-operator<<)**(T & os, const [PolyhedronInclusionNodeIO](structmodel_1_1_polyhedron_inclusion_node_i_o)< dim > & ds)  |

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

Updated on 2026-07-29 at 15:48:48 +0000
