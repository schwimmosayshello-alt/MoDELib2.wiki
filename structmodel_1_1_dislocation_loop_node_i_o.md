---

![Diagram](images/structmodel_1_1_dislocation_loop_node_i_o__coll__graph.jpg)
title: model::DislocationLoopNodeIO

---

# model::DislocationLoopNodeIO



 [More...](#detailed-description)


`#include <DislocationLoopNodeIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_dislocation_loop_node_i_o#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename DislocationLoopNodeType \> <br>| **[DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o#function-dislocationloopnodeio)**(const DislocationLoopNodeType & dn) |
| | **[DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o#function-dislocationloopnodeio)**(const size_t & sID_in, const size_t & loopID_in, const [VectorDim](structmodel_1_1_dislocation_loop_node_i_o#typedef-vectordim) & P_in, const size_t & nnID, const [VectorDim](structmodel_1_1_dislocation_loop_node_i_o#typedef-vectordim) & shift, const std::pair< short int, short int > & edgeID_in) |
| | **[DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o#function-dislocationloopnodeio)**() |
| | **[DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o#function-dislocationloopnodeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[loopID](structmodel_1_1_dislocation_loop_node_i_o#variable-loopid)**  |
| size_t | **[sID](structmodel_1_1_dislocation_loop_node_i_o#variable-sid)**  |
| [VectorDim](structmodel_1_1_dislocation_loop_node_i_o#typedef-vectordim) | **[P](structmodel_1_1_dislocation_loop_node_i_o#variable-p)**  |
| size_t | **[networkNodeID](structmodel_1_1_dislocation_loop_node_i_o#variable-networknodeid)**  |
| [VectorDim](structmodel_1_1_dislocation_loop_node_i_o#typedef-vectordim) | **[periodicShift](structmodel_1_1_dislocation_loop_node_i_o#variable-periodicshift)**  |
| std::pair< short int, short int > | **[edgeIDs](structmodel_1_1_dislocation_loop_node_i_o#variable-edgeids)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_dislocation_loop_node_i_o#friend-operator<<)**(T & os, const [DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o)< dim > & ds)  |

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

Updated on 2026-07-29 at 15:47:13 +0000
