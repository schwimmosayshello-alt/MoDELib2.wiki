---

![Diagram](images/structmodel_1_1_slip_system__inherit__graph.jpg)
title: model::SlipSystem

---

# model::SlipSystem






`#include <SlipSystem.h>`

Inherits from [model::StaticID< SlipSystem >](classmodel_1_1_static_i_d)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_slip_system#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_slip_system#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SlipSystem](structmodel_1_1_slip_system#function-slipsystem)**(const [GlidePlaneBase](structmodel_1_1_glide_plane_base) & n_in, const [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< 3 > & slip_in, const std::shared_ptr< [DislocationMobility](structmodel_1_1_dislocation_mobility) > & mobility_in, const std::shared_ptr< [GlidePlaneNoise](structmodel_1_1_glide_plane_noise) > & planeNoise_in) |
| bool | **[isPartial](structmodel_1_1_slip_system#function-ispartial)**() const |
| bool | **[isSameAs](structmodel_1_1_slip_system#function-issameas)**(const [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< 3 > & s1, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< 3 > & n1) |
| Eigen::Matrix< double, 2, 1 > | **[globalToLocal](structmodel_1_1_slip_system#function-globaltolocal)**(const [VectorDim](structmodel_1_1_slip_system#typedef-vectordim) & x) const |
| [VectorDim](structmodel_1_1_slip_system#typedef-vectordim) | **[localToGlobal](structmodel_1_1_slip_system#function-localtoglobal)**(const Eigen::Matrix< double, 2, 1 > & x) const |
| std::tuple< Eigen::Matrix< double, 3, 3 >, double, double > | **[gridInterp](structmodel_1_1_slip_system#function-gridinterp)**(const [VectorDim](structmodel_1_1_slip_system#typedef-vectordim) & x) const |
| std::tuple< Eigen::Matrix< double, 3, 3 >, double, double > | **[gridVal](structmodel_1_1_slip_system#function-gridval)**(const Eigen::Array< int, 2, 1 > & idx) const |
| double | **[velocity](structmodel_1_1_slip_system#function-velocity)**(const [MatrixDim](structmodel_1_1_slip_system#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_slip_system#typedef-vectordim) & xi, const double & T) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [GlidePlaneBase](structmodel_1_1_glide_plane_base) & | **[n](structmodel_1_1_slip_system#variable-n)**  |
| const [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< 3 > | **[s](structmodel_1_1_slip_system#variable-s)**  |
| const [VectorDim](structmodel_1_1_slip_system#typedef-vectordim) | **[unitNormal](structmodel_1_1_slip_system#variable-unitnormal)**  |
| const [VectorDim](structmodel_1_1_slip_system#typedef-vectordim) | **[unitSlip](structmodel_1_1_slip_system#variable-unitslip)**  |
| const [VectorDim](structmodel_1_1_slip_system#typedef-vectordim) | **[unitSlipFull](structmodel_1_1_slip_system#variable-unitslipfull)**  |
| const [MatrixDim](structmodel_1_1_slip_system#typedef-matrixdim) | **[G2Lfull](structmodel_1_1_slip_system#variable-g2lfull)**  |
| const std::shared_ptr< [DislocationMobility](structmodel_1_1_dislocation_mobility) > | **[mobility](structmodel_1_1_slip_system#variable-mobility)**  |
| const std::shared_ptr< [GlidePlaneNoise](structmodel_1_1_glide_plane_noise) > | **[planeNoise](structmodel_1_1_slip_system#variable-planenoise)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< SlipSystem >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< SlipSystem >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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

Updated on 2026-08-28 at 17:54:00 +0000
