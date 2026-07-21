---
title: model::GrainBoundaryMobility

---

# model::GrainBoundaryMobility






`#include <GrainBoundaryMobility.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_grain_boundary_mobility.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_grain_boundary_mobility.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename DislocationMobilityType \> <br>| **[GrainBoundaryMobility](Classes/structmodel_1_1_grain_boundary_mobility.md#function-grainboundarymobility)**(const DislocationMobilityType & dm, const double & spacing, const double & gbE) |
| double | **[velocity](Classes/structmodel_1_1_grain_boundary_mobility.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_grain_boundary_mobility.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_grain_boundary_mobility.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_grain_boundary_mobility.md#typedef-vectordim) & , const [VectorDim](Classes/structmodel_1_1_grain_boundary_mobility.md#typedef-vectordim) & n, const double & T) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB](Classes/structmodel_1_1_grain_boundary_mobility.md#variable-kb)** <br>Boltzmann constant in [eV].  |
| const double | **[B0](Classes/structmodel_1_1_grain_boundary_mobility.md#variable-b0)**  |
| const double | **[B1](Classes/structmodel_1_1_grain_boundary_mobility.md#variable-b1)**  |
| const double | **[dH0](Classes/structmodel_1_1_grain_boundary_mobility.md#variable-dh0)**  |
| const double | **[tauP](Classes/structmodel_1_1_grain_boundary_mobility.md#variable-taup)**  |

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,3,3> model::GrainBoundaryMobility::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::GrainBoundaryMobility::VectorDim;
```


## Public Functions Documentation

### function GrainBoundaryMobility

```cpp
template <typename DislocationMobilityType >
inline GrainBoundaryMobility(
    const DislocationMobilityType & dm,
    const double & spacing,
    const double & gbE
)
```


Empty constructor is required by constexpr


### function velocity

```cpp
inline double velocity(
    const MatrixDim & S,
    const VectorDim & b,
    const VectorDim & ,
    const VectorDim & n,
    const double & T
) const
```


## Public Attributes Documentation

### variable kB

```cpp
static constexpr double kB =8.617e-5;
```

Boltzmann constant in [eV]. 

### variable B0

```cpp
const double B0;
```


### variable B1

```cpp
const double B1;
```


### variable dH0

```cpp
const double dH0;
```


### variable tauP

```cpp
const double tauP;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000