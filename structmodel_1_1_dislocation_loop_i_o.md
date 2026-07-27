---
title: model::DislocationLoopIO

---

# model::DislocationLoopIO



 [More...](#detailed-description)


`#include <DislocationLoopIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[DislocationLoopType](Classes/structmodel_1_1_dislocation_loop_i_o.md#enum-dislocationlooptype)** { GLISSILELOOP, SESSILELOOP, VIRTUALLOOP} |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_loop_i_o.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename DislocationLoopType \> <br>| **[DislocationLoopIO](Classes/structmodel_1_1_dislocation_loop_i_o.md#function-dislocationloopio)**(const [DislocationLoopType](Classes/structmodel_1_1_dislocation_loop_i_o.md#enum-dislocationlooptype) & dL) |
| | **[DislocationLoopIO](Classes/structmodel_1_1_dislocation_loop_i_o.md#function-dislocationloopio)**(const size_t & sID_in, const [VectorDim](Classes/structmodel_1_1_dislocation_loop_i_o.md#typedef-vectordim) & B_in, const [VectorDim](Classes/structmodel_1_1_dislocation_loop_i_o.md#typedef-vectordim) & N_in, const [VectorDim](Classes/structmodel_1_1_dislocation_loop_i_o.md#typedef-vectordim) & P_in, const size_t & grainID_in, const int & loopType_in) |
| | **[DislocationLoopIO](Classes/structmodel_1_1_dislocation_loop_i_o.md#function-dislocationloopio)**() |
| | **[DislocationLoopIO](Classes/structmodel_1_1_dislocation_loop_i_o.md#function-dislocationloopio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[sID](Classes/structmodel_1_1_dislocation_loop_i_o.md#variable-sid)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_loop_i_o.md#typedef-vectordim) | **[B](Classes/structmodel_1_1_dislocation_loop_i_o.md#variable-b)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_loop_i_o.md#typedef-vectordim) | **[N](Classes/structmodel_1_1_dislocation_loop_i_o.md#variable-n)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_loop_i_o.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_dislocation_loop_i_o.md#variable-p)**  |
| size_t | **[grainID](Classes/structmodel_1_1_dislocation_loop_i_o.md#variable-grainid)**  |
| int | **[loopType](Classes/structmodel_1_1_dislocation_loop_i_o.md#variable-looptype)**  |
| std::tuple< double, double, double, double > | **[loopLength](Classes/structmodel_1_1_dislocation_loop_i_o.md#variable-looplength)**  |
| double | **[slippedArea](Classes/structmodel_1_1_dislocation_loop_i_o.md#variable-slippedarea)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_dislocation_loop_i_o.md#friend-operator<<)**(T & os, const [DislocationLoopIO](Classes/structmodel_1_1_dislocation_loop_i_o.md)< dim > & ds)  |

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

Updated on 2026-07-27 at 18:56:10 +0000