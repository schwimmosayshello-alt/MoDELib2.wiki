---

![Diagram](images/structmodel_1_1_dislocation_loop_link_i_o__coll__graph.jpg)
title: model::DislocationLoopLinkIO

---

# model::DislocationLoopLinkIO



 [More...](#detailed-description)


`#include <DislocationLoopLinkIO.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename LoopLinkType \> <br>| **[DislocationLoopLinkIO](structmodel_1_1_dislocation_loop_link_i_o#function-dislocationlooplinkio)**(const LoopLinkType & ll) |
| | **[DislocationLoopLinkIO](structmodel_1_1_dislocation_loop_link_i_o#function-dislocationlooplinkio)**(const size_t & loopID_in, const size_t & sourceID_in, const size_t & sinkID_in, const bool & hasNetworkLink_in, const int & meshLocation_in) |
| | **[DislocationLoopLinkIO](structmodel_1_1_dislocation_loop_link_i_o#function-dislocationlooplinkio)**() |
| | **[DislocationLoopLinkIO](structmodel_1_1_dislocation_loop_link_i_o#function-dislocationlooplinkio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[loopID](structmodel_1_1_dislocation_loop_link_i_o#variable-loopid)**  |
| size_t | **[sourceID](structmodel_1_1_dislocation_loop_link_i_o#variable-sourceid)**  |
| size_t | **[sinkID](structmodel_1_1_dislocation_loop_link_i_o#variable-sinkid)**  |
| bool | **[hasNetworkLink](structmodel_1_1_dislocation_loop_link_i_o#variable-hasnetworklink)**  |
| int | **[meshLocation](structmodel_1_1_dislocation_loop_link_i_o#variable-meshlocation)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_dislocation_loop_link_i_o#friend-operator<<)**(T & os, const [DislocationLoopLinkIO](structmodel_1_1_dislocation_loop_link_i_o)< dim > & ds)  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::DislocationLoopLinkIO;
```

## Public Functions Documentation

### function DislocationLoopLinkIO

```cpp
template <typename LoopLinkType >
inline DislocationLoopLinkIO(
    const LoopLinkType & ll
)
```


### function DislocationLoopLinkIO

```cpp
inline DislocationLoopLinkIO(
    const size_t & loopID_in,
    const size_t & sourceID_in,
    const size_t & sinkID_in,
    const bool & hasNetworkLink_in,
    const int & meshLocation_in
)
```


### function DislocationLoopLinkIO

```cpp
inline DislocationLoopLinkIO()
```


### function DislocationLoopLinkIO

```cpp
inline DislocationLoopLinkIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable loopID

```cpp
size_t loopID;
```


### variable sourceID

```cpp
size_t sourceID;
```


### variable sinkID

```cpp
size_t sinkID;
```


### variable hasNetworkLink

```cpp
bool hasNetworkLink;
```


### variable meshLocation

```cpp
int meshLocation;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const DislocationLoopLinkIO< dim > & ds
);
```


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
