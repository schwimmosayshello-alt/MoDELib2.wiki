---
title: model::TransmitSegment

---

# model::TransmitSegment



 [More...](#detailed-description)


`#include <TransmitSegment.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef DislocationSegmentType::VectorDim | **[VectorDim](Classes/structmodel_1_1_transmit_segment.md#typedef-vectordim)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< DislocationSegmentType::dim > | **[LatticeVectorType](Classes/structmodel_1_1_transmit_segment.md#typedef-latticevectortype)**  |
| typedef DislocationSegmentType::NodeType | **[NodeType](Classes/structmodel_1_1_transmit_segment.md#typedef-nodetype)**  |
| typedef std::map< double, std::pair< [SlipSystem](Classes/structmodel_1_1_slip_system.md), const [GrainBoundary](Classes/classmodel_1_1_grain_boundary.md)< [dim](Classes/structmodel_1_1_transmit_segment.md#variable-dim) > *const  > > | **[MapType](Classes/structmodel_1_1_transmit_segment.md#typedef-maptype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TransmitSegment](Classes/structmodel_1_1_transmit_segment.md#function-transmitsegment)**(const DislocationSegmentType & ds) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_transmit_segment.md#variable-dim)**  |
| const size_t | **[sourceID](Classes/structmodel_1_1_transmit_segment.md#variable-sourceid)**  |
| const size_t | **[sinkID](Classes/structmodel_1_1_transmit_segment.md#variable-sinkid)**  |
| const [LatticeVectorType](Classes/structmodel_1_1_transmit_segment.md#typedef-latticevectortype) | **[originalBurgers](Classes/structmodel_1_1_transmit_segment.md#variable-originalburgers)**  |
| bool | **[isValidTransmission](Classes/structmodel_1_1_transmit_segment.md#variable-isvalidtransmission)**  |
| [VectorDim](Classes/structmodel_1_1_transmit_segment.md#typedef-vectordim) | **[transmitSourceP](Classes/structmodel_1_1_transmit_segment.md#variable-transmitsourcep)**  |
| [VectorDim](Classes/structmodel_1_1_transmit_segment.md#typedef-vectordim) | **[transmitSinkP](Classes/structmodel_1_1_transmit_segment.md#variable-transmitsinkp)**  |
| const [Grain](Classes/classmodel_1_1_grain.md)< [dim](Classes/structmodel_1_1_transmit_segment.md#variable-dim) > * | **[transmitGrain](Classes/structmodel_1_1_transmit_segment.md#variable-transmitgrain)**  |
| std::unique_ptr< [LatticeVectorType](Classes/structmodel_1_1_transmit_segment.md#typedef-latticevectortype) > | **[transmitBurgers](Classes/structmodel_1_1_transmit_segment.md#variable-transmitburgers)**  |
| std::unique_ptr< [LatticeVectorType](Classes/structmodel_1_1_transmit_segment.md#typedef-latticevectortype) > | **[transmitMidpoint](Classes/structmodel_1_1_transmit_segment.md#variable-transmitmidpoint)**  |

## Detailed Description

```cpp
template <typename DislocationSegmentType >
struct model::TransmitSegment;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef DislocationSegmentType::VectorDim model::TransmitSegment< DislocationSegmentType >::VectorDim;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<DislocationSegmentType::dim> model::TransmitSegment< DislocationSegmentType >::LatticeVectorType;
```


### typedef NodeType

```cpp
typedef DislocationSegmentType::NodeType model::TransmitSegment< DislocationSegmentType >::NodeType;
```


### typedef MapType

```cpp
typedef std::map<double,std::pair<SlipSystem,const GrainBoundary<dim>* const> > model::TransmitSegment< DislocationSegmentType >::MapType;
```


## Public Functions Documentation

### function TransmitSegment

```cpp
inline TransmitSegment(
    const DislocationSegmentType & ds
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =DislocationSegmentType::dim;
```


### variable sourceID

```cpp
const size_t sourceID;
```


### variable sinkID

```cpp
const size_t sinkID;
```


### variable originalBurgers

```cpp
const LatticeVectorType originalBurgers;
```


### variable isValidTransmission

```cpp
bool isValidTransmission;
```


### variable transmitSourceP

```cpp
VectorDim transmitSourceP;
```


### variable transmitSinkP

```cpp
VectorDim transmitSinkP;
```


### variable transmitGrain

```cpp
const Grain< dim > * transmitGrain;
```


### variable transmitBurgers

```cpp
std::unique_ptr< LatticeVectorType > transmitBurgers;
```


### variable transmitMidpoint

```cpp
std::unique_ptr< LatticeVectorType > transmitMidpoint;
```


-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000