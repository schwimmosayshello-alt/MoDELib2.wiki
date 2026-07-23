---
title: model::GrainBoundaryTransmissionEnergyModel< 1 >

---

# model::GrainBoundaryTransmissionEnergyModel< 1 >






`#include <GrainBoundaryTransmission.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename SegmentType \> <br>double | **[dGdirect](Classes/structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4.md#function-dgdirect)**(const SegmentType & seg, const Eigen::Matrix< double, SegmentType::dim, 1 > & grain2OutNormal, const Eigen::Matrix< double, SegmentType::dim, 1 > & b2, const Eigen::Matrix< double, SegmentType::dim, 1 > & n2) |
| template <typename SegmentType \> <br>double | **[dGindirect](Classes/structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4.md#function-dgindirect)**(const SegmentType & seg, const Eigen::Matrix< double, SegmentType::dim, 1 > & grain2OutNormal, const Eigen::Matrix< double, SegmentType::dim, 1 > & b2, const Eigen::Matrix< double, SegmentType::dim, 1 > & n2) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[alpha](Classes/structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4.md#variable-alpha)**  |
| constexpr double | **[lambda](Classes/structmodel_1_1_grain_boundary_transmission_energy_model_3_011_01_4.md#variable-lambda)**  |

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

Updated on 2026-07-23 at 17:38:50 +0000