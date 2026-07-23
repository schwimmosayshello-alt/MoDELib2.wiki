---
title: model::DislocationLoopLinkIO

---

# model::DislocationLoopLinkIO



 [More...](#detailed-description)


`#include <DislocationLoopLinkIO.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename LoopLinkType \> <br>| **[DislocationLoopLinkIO](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#function-dislocationlooplinkio)**(const LoopLinkType & ll) |
| | **[DislocationLoopLinkIO](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#function-dislocationlooplinkio)**(const size_t & loopID_in, const size_t & sourceID_in, const size_t & sinkID_in, const bool & hasNetworkLink_in, const int & meshLocation_in) |
| | **[DislocationLoopLinkIO](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#function-dislocationlooplinkio)**() |
| | **[DislocationLoopLinkIO](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#function-dislocationlooplinkio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[loopID](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#variable-loopid)**  |
| size_t | **[sourceID](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#variable-sourceid)**  |
| size_t | **[sinkID](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#variable-sinkid)**  |
| bool | **[hasNetworkLink](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#variable-hasnetworklink)**  |
| int | **[meshLocation](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#variable-meshlocation)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_dislocation_loop_link_i_o.md#friend-operator<<)**(T & os, const [DislocationLoopLinkIO](Classes/structmodel_1_1_dislocation_loop_link_i_o.md)< dim > & ds)  |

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

Updated on 2026-07-23 at 17:57:58 +0000