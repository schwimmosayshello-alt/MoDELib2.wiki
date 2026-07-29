---

![Diagram](images/structmodel_1_1_dislocation_segment_i_o__coll__graph.jpg)
title: model::DislocationSegmentIO

---

# model::DislocationSegmentIO



 [More...](#detailed-description)


`#include <DislocationSegmentIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_dislocation_segment_i_o#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationSegmentIO](structmodel_1_1_dislocation_segment_i_o#function-dislocationsegmentio)**(const size_t & sourceID_in, const size_t & sinkID_in) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sourceID](structmodel_1_1_dislocation_segment_i_o#variable-sourceid)**  |
| const size_t | **[sinkID](structmodel_1_1_dislocation_segment_i_o#variable-sinkid)**  |
| [VectorDim](structmodel_1_1_dislocation_segment_i_o#typedef-vectordim) | **[b](structmodel_1_1_dislocation_segment_i_o#variable-b)**  |
| [VectorDim](structmodel_1_1_dislocation_segment_i_o#typedef-vectordim) | **[n](structmodel_1_1_dislocation_segment_i_o#variable-n)**  |
| int | **[meshLocation](structmodel_1_1_dislocation_segment_i_o#variable-meshlocation)**  |
| std::set< int > | **[grainIDs](structmodel_1_1_dislocation_segment_i_o#variable-grainids)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_dislocation_segment_i_o#friend-operator<<)**(T & os, const [DislocationSegmentIO](structmodel_1_1_dislocation_segment_i_o)< dim > & ds)  |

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

Updated on 2026-07-29 at 15:48:48 +0000
