---
title: model::DislocationLoopNodeIO

---

# model::DislocationLoopNodeIO



 [More...](#detailed-description)


`#include <DislocationLoopNodeIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename DislocationLoopNodeType \> <br>| **[DislocationLoopNodeIO](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#function-dislocationloopnodeio)**(const DislocationLoopNodeType & dn) |
| | **[DislocationLoopNodeIO](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#function-dislocationloopnodeio)**(const size_t & sID_in, const size_t & loopID_in, const [VectorDim](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#typedef-vectordim) & P_in, const size_t & nnID, const [VectorDim](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#typedef-vectordim) & shift, const std::pair< short int, short int > & edgeID_in) |
| | **[DislocationLoopNodeIO](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#function-dislocationloopnodeio)**() |
| | **[DislocationLoopNodeIO](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#function-dislocationloopnodeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[loopID](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#variable-loopid)**  |
| size_t | **[sID](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#variable-sid)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#variable-p)**  |
| size_t | **[networkNodeID](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#variable-networknodeid)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#typedef-vectordim) | **[periodicShift](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#variable-periodicshift)**  |
| std::pair< short int, short int > | **[edgeIDs](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#variable-edgeids)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_dislocation_loop_node_i_o.md#friend-operator<<)**(T & os, const [DislocationLoopNodeIO](Classes/structmodel_1_1_dislocation_loop_node_i_o.md)< dim > & ds)  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::DislocationLoopNodeIO;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DislocationLoopNodeIO< dim >::VectorDim;
```


## Public Functions Documentation

### function DislocationLoopNodeIO

```cpp
template <typename DislocationLoopNodeType >
inline DislocationLoopNodeIO(
    const DislocationLoopNodeType & dn
)
```


### function DislocationLoopNodeIO

```cpp
inline DislocationLoopNodeIO(
    const size_t & sID_in,
    const size_t & loopID_in,
    const VectorDim & P_in,
    const size_t & nnID,
    const VectorDim & shift,
    const std::pair< short int, short int > & edgeID_in
)
```


### function DislocationLoopNodeIO

```cpp
inline DislocationLoopNodeIO()
```


### function DislocationLoopNodeIO

```cpp
inline DislocationLoopNodeIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable loopID

```cpp
size_t loopID;
```


### variable sID

```cpp
size_t sID;
```


### variable P

```cpp
VectorDim P;
```


### variable networkNodeID

```cpp
size_t networkNodeID;
```


### variable periodicShift

```cpp
VectorDim periodicShift;
```


### variable edgeIDs

```cpp
std::pair< short int, short int > edgeIDs;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const DislocationLoopNodeIO< dim > & ds
);
```


-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000