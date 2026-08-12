---

![Diagram](images/structmodel_1_1_dissociate_segment__coll__graph.jpg)
title: model::DissociateSegment

---

# model::DissociateSegment



 [More...](#detailed-description)


`#include <DissociateSegment.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef DislocationSegmentType::VectorDim | **[VectorDim](structmodel_1_1_dissociate_segment#typedef-vectordim)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< DislocationSegmentType::dim > | **[LatticeVectorType](structmodel_1_1_dissociate_segment#typedef-latticevectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DissociateSegment](structmodel_1_1_dissociate_segment#function-dissociatesegment)**(const DislocationSegmentType & ds) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_dissociate_segment#variable-dim)**  |
| constexpr double | **[dissociateDistance](structmodel_1_1_dissociate_segment#variable-dissociatedistance)**  |
| const size_t | **[sourceID](structmodel_1_1_dissociate_segment#variable-sourceid)**  |
| const size_t | **[sinkID](structmodel_1_1_dissociate_segment#variable-sinkid)**  |
| const [Grain](classmodel_1_1_grain)< [dim](structmodel_1_1_dissociate_segment#variable-dim) > & | **[grain](structmodel_1_1_dissociate_segment#variable-grain)**  |
| bool | **[isValidDissociation](structmodel_1_1_dissociate_segment#variable-isvaliddissociation)**  |
| [LatticeVectorType](structmodel_1_1_dissociate_segment#typedef-latticevectortype) | **[dissociateMidpoint](structmodel_1_1_dissociate_segment#variable-dissociatemidpoint)**  |
| [LatticeVectorType](structmodel_1_1_dissociate_segment#typedef-latticevectortype) | **[dissociateBurgers](structmodel_1_1_dissociate_segment#variable-dissociateburgers)**  |
| [LatticeVectorType](structmodel_1_1_dissociate_segment#typedef-latticevectortype) | **[residualBurgers](structmodel_1_1_dissociate_segment#variable-residualburgers)**  |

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

Updated on 2026-08-12 at 16:23:39 +0000
