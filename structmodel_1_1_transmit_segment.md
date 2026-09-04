---

![Diagram](images/structmodel_1_1_transmit_segment__coll__graph.jpg)
title: model::TransmitSegment

---

# model::TransmitSegment



 [More...](#detailed-description)


`#include <TransmitSegment.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef DislocationSegmentType::VectorDim | **[VectorDim](structmodel_1_1_transmit_segment#typedef-vectordim)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< DislocationSegmentType::dim > | **[LatticeVectorType](structmodel_1_1_transmit_segment#typedef-latticevectortype)**  |
| typedef DislocationSegmentType::NodeType | **[NodeType](structmodel_1_1_transmit_segment#typedef-nodetype)**  |
| typedef std::map< double, std::pair< [SlipSystem](structmodel_1_1_slip_system), const [GrainBoundary](classmodel_1_1_grain_boundary)< [dim](structmodel_1_1_transmit_segment#variable-dim) > *const  > > | **[MapType](structmodel_1_1_transmit_segment#typedef-maptype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TransmitSegment](structmodel_1_1_transmit_segment#function-transmitsegment)**(const DislocationSegmentType & ds) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_transmit_segment#variable-dim)**  |
| const size_t | **[sourceID](structmodel_1_1_transmit_segment#variable-sourceid)**  |
| const size_t | **[sinkID](structmodel_1_1_transmit_segment#variable-sinkid)**  |
| const [LatticeVectorType](structmodel_1_1_transmit_segment#typedef-latticevectortype) | **[originalBurgers](structmodel_1_1_transmit_segment#variable-originalburgers)**  |
| bool | **[isValidTransmission](structmodel_1_1_transmit_segment#variable-isvalidtransmission)**  |
| [VectorDim](structmodel_1_1_transmit_segment#typedef-vectordim) | **[transmitSourceP](structmodel_1_1_transmit_segment#variable-transmitsourcep)**  |
| [VectorDim](structmodel_1_1_transmit_segment#typedef-vectordim) | **[transmitSinkP](structmodel_1_1_transmit_segment#variable-transmitsinkp)**  |
| const [Grain](classmodel_1_1_grain)< [dim](structmodel_1_1_transmit_segment#variable-dim) > * | **[transmitGrain](structmodel_1_1_transmit_segment#variable-transmitgrain)**  |
| std::unique_ptr< [LatticeVectorType](structmodel_1_1_transmit_segment#typedef-latticevectortype) > | **[transmitBurgers](structmodel_1_1_transmit_segment#variable-transmitburgers)**  |
| std::unique_ptr< [LatticeVectorType](structmodel_1_1_transmit_segment#typedef-latticevectortype) > | **[transmitMidpoint](structmodel_1_1_transmit_segment#variable-transmitmidpoint)**  |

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

Updated on 2026-09-04 at 15:28:05 +0000
