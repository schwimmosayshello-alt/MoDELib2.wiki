---

![Diagram](images/structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4__coll__graph.jpg)
title: model::GrainBoundaryTransmissionEnergyModel< 1 >

---

# model::GrainBoundaryTransmissionEnergyModel< 1 >






`#include <GrainBoundaryTransmission.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename SegmentType \> <br>double | **[dGdirect](structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4#function-dgdirect)**(const SegmentType & seg, const Eigen::Matrix< double, SegmentType::dim, 1 > & grain2OutNormal, const Eigen::Matrix< double, SegmentType::dim, 1 > & b2, const Eigen::Matrix< double, SegmentType::dim, 1 > & n2) |
| template <typename SegmentType \> <br>double | **[dGindirect](structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4#function-dgindirect)**(const SegmentType & seg, const Eigen::Matrix< double, SegmentType::dim, 1 > & grain2OutNormal, const Eigen::Matrix< double, SegmentType::dim, 1 > & b2, const Eigen::Matrix< double, SegmentType::dim, 1 > & n2) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[alpha](structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4#variable-alpha)**  |
| constexpr double | **[lambda](structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4#variable-lambda)**  |

## Public Functions Documentation

### function dGdirect

```cpp
template <typename SegmentType >
static inline double dGdirect(
    const SegmentType & seg,
    const Eigen::Matrix< double, SegmentType::dim, 1 > & grain2OutNormal,
    const Eigen::Matrix< double, SegmentType::dim, 1 > & b2,
    const Eigen::Matrix< double, SegmentType::dim, 1 > & n2
)
```


### function dGindirect

```cpp
template <typename SegmentType >
static inline double dGindirect(
    const SegmentType & seg,
    const Eigen::Matrix< double, SegmentType::dim, 1 > & grain2OutNormal,
    const Eigen::Matrix< double, SegmentType::dim, 1 > & b2,
    const Eigen::Matrix< double, SegmentType::dim, 1 > & n2
)
```


## Public Attributes Documentation

### variable alpha

```cpp
static constexpr double alpha =1.0;
```


### variable lambda

```cpp
static constexpr double lambda =5.0;
```


-------------------------------

Updated on 2026-07-29 at 15:53:54 +0000
