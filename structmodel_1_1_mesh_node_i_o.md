---
title: model::MeshNodeIO

---

# model::MeshNodeIO



 [More...](#detailed-description)


`#include <MeshNodeIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_mesh_node_i_o.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename ElementType \> <br>| **[MeshNodeIO](Classes/structmodel_1_1_mesh_node_i_o.md#function-meshnodeio)**(const [FEMnodeEvaluation](Classes/structmodel_1_1_f_e_mnode_evaluation.md)< ElementType, dim, 1 > & node) |
| | **[MeshNodeIO](Classes/structmodel_1_1_mesh_node_i_o.md#function-meshnodeio)**(const size_t & nodeID_in, const [VectorDim](Classes/structmodel_1_1_mesh_node_i_o.md#typedef-vectordim) & disp) |
| | **[MeshNodeIO](Classes/structmodel_1_1_mesh_node_i_o.md#function-meshnodeio)**() |
| | **[MeshNodeIO](Classes/structmodel_1_1_mesh_node_i_o.md#function-meshnodeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[nodeID](Classes/structmodel_1_1_mesh_node_i_o.md#variable-nodeid)**  |
| [VectorDim](Classes/structmodel_1_1_mesh_node_i_o.md#typedef-vectordim) | **[displacement](Classes/structmodel_1_1_mesh_node_i_o.md#variable-displacement)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_mesh_node_i_o.md#friend-operator<<)**(T & os, const [MeshNodeIO](Classes/structmodel_1_1_mesh_node_i_o.md)< dim > & ds)  |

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

Updated on 2026-07-28 at 14:36:35 +0000