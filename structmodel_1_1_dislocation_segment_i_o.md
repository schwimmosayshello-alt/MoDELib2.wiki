---
title: model::DislocationSegmentIO

---

# model::DislocationSegmentIO



 [More...](#detailed-description)


`#include <DislocationSegmentIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_segment_i_o.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationSegmentIO](Classes/structmodel_1_1_dislocation_segment_i_o.md#function-dislocationsegmentio)**(const size_t & sourceID_in, const size_t & sinkID_in) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sourceID](Classes/structmodel_1_1_dislocation_segment_i_o.md#variable-sourceid)**  |
| const size_t | **[sinkID](Classes/structmodel_1_1_dislocation_segment_i_o.md#variable-sinkid)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_segment_i_o.md#typedef-vectordim) | **[b](Classes/structmodel_1_1_dislocation_segment_i_o.md#variable-b)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_segment_i_o.md#typedef-vectordim) | **[n](Classes/structmodel_1_1_dislocation_segment_i_o.md#variable-n)**  |
| int | **[meshLocation](Classes/structmodel_1_1_dislocation_segment_i_o.md#variable-meshlocation)**  |
| std::set< int > | **[grainIDs](Classes/structmodel_1_1_dislocation_segment_i_o.md#variable-grainids)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_dislocation_segment_i_o.md#friend-operator<<)**(T & os, const [DislocationSegmentIO](Classes/structmodel_1_1_dislocation_segment_i_o.md)< dim > & ds)  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::DislocationSegmentIO;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DislocationSegmentIO< dim >::VectorDim;
```


## Public Functions Documentation

### function DislocationSegmentIO

```cpp
inline DislocationSegmentIO(
    const size_t & sourceID_in,
    const size_t & sinkID_in
)
```


## Public Attributes Documentation

### variable sourceID

```cpp
const size_t sourceID;
```


### variable sinkID

```cpp
const size_t sinkID;
```


### variable b

```cpp
VectorDim b;
```


### variable n

```cpp
VectorDim n;
```


### variable meshLocation

```cpp
int meshLocation;
```


### variable grainIDs

```cpp
std::set< int > grainIDs;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const DislocationSegmentIO< dim > & ds
);
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000