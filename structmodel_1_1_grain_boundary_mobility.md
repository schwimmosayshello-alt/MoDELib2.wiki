---

![Diagram](images/structmodel_1_1_grain_boundary_mobility__coll__graph.jpg)
title: model::GrainBoundaryMobility

---

# model::GrainBoundaryMobility






`#include <GrainBoundaryMobility.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_grain_boundary_mobility#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_grain_boundary_mobility#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename DislocationMobilityType \> <br>| **[GrainBoundaryMobility](structmodel_1_1_grain_boundary_mobility#function-grainboundarymobility)**(const DislocationMobilityType & dm, const double & spacing, const double & gbE) |
| double | **[velocity](structmodel_1_1_grain_boundary_mobility#function-velocity)**(const [MatrixDim](structmodel_1_1_grain_boundary_mobility#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_grain_boundary_mobility#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_grain_boundary_mobility#typedef-vectordim) & , const [VectorDim](structmodel_1_1_grain_boundary_mobility#typedef-vectordim) & n, const double & T) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB](structmodel_1_1_grain_boundary_mobility#variable-kb)** <br>Boltzmann constant in [eV].  |
| const double | **[B0](structmodel_1_1_grain_boundary_mobility#variable-b0)**  |
| const double | **[B1](structmodel_1_1_grain_boundary_mobility#variable-b1)**  |
| const double | **[dH0](structmodel_1_1_grain_boundary_mobility#variable-dh0)**  |
| const double | **[tauP](structmodel_1_1_grain_boundary_mobility#variable-taup)**  |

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

Updated on 2026-07-29 at 15:53:54 +0000
