---
title: model::SlipSystem

---

# model::SlipSystem






`#include <SlipSystem.h>`

Inherits from [model::StaticID< SlipSystem >](Classes/classmodel_1_1_static_i_d.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_slip_system.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_slip_system.md#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SlipSystem](Classes/structmodel_1_1_slip_system.md#function-slipsystem)**(const [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) & n_in, const [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< 3 > & slip_in, const std::shared_ptr< [DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md) > & mobility_in, const std::shared_ptr< [GlidePlaneNoise](Classes/structmodel_1_1_glide_plane_noise.md) > & planeNoise_in) |
| bool | **[isPartial](Classes/structmodel_1_1_slip_system.md#function-ispartial)**() const |
| bool | **[isSameAs](Classes/structmodel_1_1_slip_system.md#function-issameas)**(const [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< 3 > & s1, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< 3 > & n1) |
| Eigen::Matrix< double, 2, 1 > | **[globalToLocal](Classes/structmodel_1_1_slip_system.md#function-globaltolocal)**(const [VectorDim](Classes/structmodel_1_1_slip_system.md#typedef-vectordim) & x) const |
| [VectorDim](Classes/structmodel_1_1_slip_system.md#typedef-vectordim) | **[localToGlobal](Classes/structmodel_1_1_slip_system.md#function-localtoglobal)**(const Eigen::Matrix< double, 2, 1 > & x) const |
| std::tuple< Eigen::Matrix< double, 3, 3 >, double, double > | **[gridInterp](Classes/structmodel_1_1_slip_system.md#function-gridinterp)**(const [VectorDim](Classes/structmodel_1_1_slip_system.md#typedef-vectordim) & x) const |
| std::tuple< Eigen::Matrix< double, 3, 3 >, double, double > | **[gridVal](Classes/structmodel_1_1_slip_system.md#function-gridval)**(const Eigen::Array< int, 2, 1 > & idx) const |
| double | **[velocity](Classes/structmodel_1_1_slip_system.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_slip_system.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_slip_system.md#typedef-vectordim) & xi, const double & T) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) & | **[n](Classes/structmodel_1_1_slip_system.md#variable-n)**  |
| const [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< 3 > | **[s](Classes/structmodel_1_1_slip_system.md#variable-s)**  |
| const [VectorDim](Classes/structmodel_1_1_slip_system.md#typedef-vectordim) | **[unitNormal](Classes/structmodel_1_1_slip_system.md#variable-unitnormal)**  |
| const [VectorDim](Classes/structmodel_1_1_slip_system.md#typedef-vectordim) | **[unitSlip](Classes/structmodel_1_1_slip_system.md#variable-unitslip)**  |
| const [VectorDim](Classes/structmodel_1_1_slip_system.md#typedef-vectordim) | **[unitSlipFull](Classes/structmodel_1_1_slip_system.md#variable-unitslipfull)**  |
| const [MatrixDim](Classes/structmodel_1_1_slip_system.md#typedef-matrixdim) | **[G2Lfull](Classes/structmodel_1_1_slip_system.md#variable-g2lfull)**  |
| const std::shared_ptr< [DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md) > | **[mobility](Classes/structmodel_1_1_slip_system.md#variable-mobility)**  |
| const std::shared_ptr< [GlidePlaneNoise](Classes/structmodel_1_1_glide_plane_noise.md) > | **[planeNoise](Classes/structmodel_1_1_slip_system.md#variable-planenoise)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< SlipSystem >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< SlipSystem >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::SlipSystem::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,3,3> model::SlipSystem::MatrixDim;
```


## Public Functions Documentation

### function SlipSystem

```cpp
SlipSystem(
    const GlidePlaneBase & n_in,
    const RationalLatticeDirection< 3 > & slip_in,
    const std::shared_ptr< DislocationMobility > & mobility_in,
    const std::shared_ptr< GlidePlaneNoise > & planeNoise_in
)
```


### function isPartial

```cpp
bool isPartial() const
```


### function isSameAs

```cpp
bool isSameAs(
    const RationalLatticeDirection< 3 > & s1,
    const ReciprocalLatticeDirection< 3 > & n1
)
```


### function globalToLocal

```cpp
Eigen::Matrix< double, 2, 1 > globalToLocal(
    const VectorDim & x
) const
```


### function localToGlobal

```cpp
VectorDim localToGlobal(
    const Eigen::Matrix< double, 2, 1 > & x
) const
```


### function gridInterp

```cpp
std::tuple< Eigen::Matrix< double, 3, 3 >, double, double > gridInterp(
    const VectorDim & x
) const
```


### function gridVal

```cpp
std::tuple< Eigen::Matrix< double, 3, 3 >, double, double > gridVal(
    const Eigen::Array< int, 2, 1 > & idx
) const
```


### function velocity

```cpp
double velocity(
    const MatrixDim & S,
    const VectorDim & xi,
    const double & T
) const
```


## Public Attributes Documentation

### variable n

```cpp
const GlidePlaneBase & n;
```


### variable s

```cpp
const RationalLatticeDirection< 3 > s;
```


### variable unitNormal

```cpp
const VectorDim unitNormal;
```


### variable unitSlip

```cpp
const VectorDim unitSlip;
```


### variable unitSlipFull

```cpp
const VectorDim unitSlipFull;
```


### variable G2Lfull

```cpp
const MatrixDim G2Lfull;
```


### variable mobility

```cpp
const std::shared_ptr< DislocationMobility > mobility;
```


### variable planeNoise

```cpp
const std::shared_ptr< GlidePlaneNoise > planeNoise;
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000