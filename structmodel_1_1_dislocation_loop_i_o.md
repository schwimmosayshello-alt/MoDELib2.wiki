---

![Diagram](images/structmodel_1_1_dislocation_loop_i_o__coll__graph.jpg)
title: model::DislocationLoopIO

---

# model::DislocationLoopIO



 [More...](#detailed-description)


`#include <DislocationLoopIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[DislocationLoopType](structmodel_1_1_dislocation_loop_i_o#enum-dislocationlooptype)** { GLISSILELOOP, SESSILELOOP, VIRTUALLOOP} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_dislocation_loop_i_o#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename DislocationLoopType \> <br>| **[DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o#function-dislocationloopio)**(const [DislocationLoopType](structmodel_1_1_dislocation_loop_i_o#enum-dislocationlooptype) & dL) |
| | **[DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o#function-dislocationloopio)**(const size_t & sID_in, const [VectorDim](structmodel_1_1_dislocation_loop_i_o#typedef-vectordim) & B_in, const [VectorDim](structmodel_1_1_dislocation_loop_i_o#typedef-vectordim) & N_in, const [VectorDim](structmodel_1_1_dislocation_loop_i_o#typedef-vectordim) & P_in, const size_t & grainID_in, const int & loopType_in) |
| | **[DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o#function-dislocationloopio)**() |
| | **[DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o#function-dislocationloopio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[sID](structmodel_1_1_dislocation_loop_i_o#variable-sid)**  |
| [VectorDim](structmodel_1_1_dislocation_loop_i_o#typedef-vectordim) | **[B](structmodel_1_1_dislocation_loop_i_o#variable-b)**  |
| [VectorDim](structmodel_1_1_dislocation_loop_i_o#typedef-vectordim) | **[N](structmodel_1_1_dislocation_loop_i_o#variable-n)**  |
| [VectorDim](structmodel_1_1_dislocation_loop_i_o#typedef-vectordim) | **[P](structmodel_1_1_dislocation_loop_i_o#variable-p)**  |
| size_t | **[grainID](structmodel_1_1_dislocation_loop_i_o#variable-grainid)**  |
| int | **[loopType](structmodel_1_1_dislocation_loop_i_o#variable-looptype)**  |
| std::tuple< double, double, double, double > | **[loopLength](structmodel_1_1_dislocation_loop_i_o#variable-looplength)**  |
| double | **[slippedArea](structmodel_1_1_dislocation_loop_i_o#variable-slippedarea)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_dislocation_loop_i_o#friend-operator<<)**(T & os, const [DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o)< dim > & ds)  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::DislocationLoopIO;
```

## Public Types Documentation

### enum DislocationLoopType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| GLISSILELOOP | |   |
| SESSILELOOP | |   |
| VIRTUALLOOP | |   |




### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DislocationLoopIO< dim >::VectorDim;
```


## Public Functions Documentation

### function DislocationLoopIO

```cpp
template <typename DislocationLoopType >
inline DislocationLoopIO(
    const DislocationLoopType & dL
)
```


### function DislocationLoopIO

```cpp
inline DislocationLoopIO(
    const size_t & sID_in,
    const VectorDim & B_in,
    const VectorDim & N_in,
    const VectorDim & P_in,
    const size_t & grainID_in,
    const int & loopType_in
)
```


### function DislocationLoopIO

```cpp
inline DislocationLoopIO()
```


### function DislocationLoopIO

```cpp
inline DislocationLoopIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable sID

```cpp
size_t sID;
```


### variable B

```cpp
VectorDim B;
```


### variable N

```cpp
VectorDim N;
```


### variable P

```cpp
VectorDim P;
```


### variable grainID

```cpp
size_t grainID;
```


### variable loopType

```cpp
int loopType;
```


### variable loopLength

```cpp
std::tuple< double, double, double, double > loopLength;
```


### variable slippedArea

```cpp
double slippedArea;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const DislocationLoopIO< dim > & ds
);
```


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
