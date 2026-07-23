---
title: model::DissociateSegment

---

# model::DissociateSegment



 [More...](#detailed-description)


`#include <DissociateSegment.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef DislocationSegmentType::VectorDim | **[VectorDim](Classes/structmodel_1_1_dissociate_segment.md#typedef-vectordim)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< DislocationSegmentType::dim > | **[LatticeVectorType](Classes/structmodel_1_1_dissociate_segment.md#typedef-latticevectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DissociateSegment](Classes/structmodel_1_1_dissociate_segment.md#function-dissociatesegment)**(const DislocationSegmentType & ds) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_dissociate_segment.md#variable-dim)**  |
| constexpr double | **[dissociateDistance](Classes/structmodel_1_1_dissociate_segment.md#variable-dissociatedistance)**  |
| const size_t | **[sourceID](Classes/structmodel_1_1_dissociate_segment.md#variable-sourceid)**  |
| const size_t | **[sinkID](Classes/structmodel_1_1_dissociate_segment.md#variable-sinkid)**  |
| const [Grain](Classes/classmodel_1_1_grain.md)< [dim](Classes/structmodel_1_1_dissociate_segment.md#variable-dim) > & | **[grain](Classes/structmodel_1_1_dissociate_segment.md#variable-grain)**  |
| bool | **[isValidDissociation](Classes/structmodel_1_1_dissociate_segment.md#variable-isvaliddissociation)**  |
| [LatticeVectorType](Classes/structmodel_1_1_dissociate_segment.md#typedef-latticevectortype) | **[dissociateMidpoint](Classes/structmodel_1_1_dissociate_segment.md#variable-dissociatemidpoint)**  |
| [LatticeVectorType](Classes/structmodel_1_1_dissociate_segment.md#typedef-latticevectortype) | **[dissociateBurgers](Classes/structmodel_1_1_dissociate_segment.md#variable-dissociateburgers)**  |
| [LatticeVectorType](Classes/structmodel_1_1_dissociate_segment.md#typedef-latticevectortype) | **[residualBurgers](Classes/structmodel_1_1_dissociate_segment.md#variable-residualburgers)**  |

## Detailed Description

```cpp
template <typename DislocationSegmentType >
struct model::DissociateSegment;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef DislocationSegmentType::VectorDim model::DissociateSegment< DislocationSegmentType >::VectorDim;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<DislocationSegmentType::dim> model::DissociateSegment< DislocationSegmentType >::LatticeVectorType;
```


## Public Functions Documentation

### function DissociateSegment

```cpp
inline DissociateSegment(
    const DislocationSegmentType & ds
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =DislocationSegmentType::dim;
```


### variable dissociateDistance

```cpp
static constexpr double dissociateDistance =5.0;
```


### variable sourceID

```cpp
const size_t sourceID;
```


### variable sinkID

```cpp
const size_t sinkID;
```


### variable grain

```cpp
const Grain< dim > & grain;
```


### variable isValidDissociation

```cpp
bool isValidDissociation;
```


### variable dissociateMidpoint

```cpp
LatticeVectorType dissociateMidpoint;
```


### variable dissociateBurgers

```cpp
LatticeVectorType dissociateBurgers;
```


### variable residualBurgers

```cpp
LatticeVectorType residualBurgers;
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000