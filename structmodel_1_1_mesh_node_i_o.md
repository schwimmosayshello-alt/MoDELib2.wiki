---

![Diagram](images/structmodel_1_1_mesh_node_i_o__coll__graph.jpg)
title: model::MeshNodeIO

---

# model::MeshNodeIO



 [More...](#detailed-description)


`#include <MeshNodeIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_mesh_node_i_o#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename ElementType \> <br>| **[MeshNodeIO](structmodel_1_1_mesh_node_i_o#function-meshnodeio)**(const [FEMnodeEvaluation](structmodel_1_1_f_e_mnode_evaluation)< ElementType, dim, 1 > & node) |
| | **[MeshNodeIO](structmodel_1_1_mesh_node_i_o#function-meshnodeio)**(const size_t & nodeID_in, const [VectorDim](structmodel_1_1_mesh_node_i_o#typedef-vectordim) & disp) |
| | **[MeshNodeIO](structmodel_1_1_mesh_node_i_o#function-meshnodeio)**() |
| | **[MeshNodeIO](structmodel_1_1_mesh_node_i_o#function-meshnodeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[nodeID](structmodel_1_1_mesh_node_i_o#variable-nodeid)**  |
| [VectorDim](structmodel_1_1_mesh_node_i_o#typedef-vectordim) | **[displacement](structmodel_1_1_mesh_node_i_o#variable-displacement)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_mesh_node_i_o#friend-operator<<)**(T & os, const [MeshNodeIO](structmodel_1_1_mesh_node_i_o)< dim > & ds)  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::MeshNodeIO;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::MeshNodeIO< dim >::VectorDim;
```


## Public Functions Documentation

### function MeshNodeIO

```cpp
template <typename ElementType >
inline MeshNodeIO(
    const FEMnodeEvaluation< ElementType, dim, 1 > & node
)
```


### function MeshNodeIO

```cpp
inline MeshNodeIO(
    const size_t & nodeID_in,
    const VectorDim & disp
)
```


### function MeshNodeIO

```cpp
inline MeshNodeIO()
```


### function MeshNodeIO

```cpp
inline MeshNodeIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable nodeID

```cpp
size_t nodeID;
```


### variable displacement

```cpp
VectorDim displacement;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const MeshNodeIO< dim > & ds
);
```


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
