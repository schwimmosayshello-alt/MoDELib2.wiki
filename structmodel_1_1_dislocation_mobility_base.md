---
title: model::DislocationMobilityBase

---

# model::DislocationMobilityBase






`#include <DislocationMobilityBase.h>`

Inherits from [model::StaticID< DislocationMobilityBase >](Classes/classmodel_1_1_static_i_d.md)

Inherited by [model::DislocationMobilityKinkPair](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md), [model::DislocationMobilityViscousDrag](Classes/structmodel_1_1_dislocation_mobility_viscous_drag.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md#function-dislocationmobilitybase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name_in) |
| virtual | **[~DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md#function-~dislocationmobilitybase)**() |
| virtual double | **[velocity](Classes/structmodel_1_1_dislocation_mobility_base.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md) > & sfg) const =0 |
| double | **[velocity](Classes/structmodel_1_1_dislocation_mobility_base.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim) & n, const double & T) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](Classes/structmodel_1_1_dislocation_mobility_base.md#variable-kb-si)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[name](Classes/structmodel_1_1_dislocation_mobility_base.md#variable-name)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< DislocationMobilityBase >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< DislocationMobilityBase >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Public Types Documentation

### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,3,3> model::DislocationMobilityBase::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::DislocationMobilityBase::VectorDim;
```


## Public Functions Documentation

### function DislocationMobilityBase

```cpp
DislocationMobilityBase(
    const std::string & name_in
)
```


### function ~DislocationMobilityBase

```cpp
inline virtual ~DislocationMobilityBase()
```


### function velocity

```cpp
virtual double velocity(
    const MatrixDim & S,
    const VectorDim & b,
    const VectorDim & n,
    const double & T,
    const double & dL,
    const double & dt,
    const std::shared_ptr< StochasticForceGenerator > & sfg
) const =0
```


**Reimplemented by**: [model::DislocationMobilityKinkPair::velocity](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#function-velocity), [model::DislocationMobilityViscousDrag::velocity](Classes/structmodel_1_1_dislocation_mobility_viscous_drag.md#function-velocity)


### function velocity

```cpp
double velocity(
    const MatrixDim & S,
    const VectorDim & b,
    const VectorDim & n,
    const double & T
) const
```


## Public Attributes Documentation

### variable kB_SI

```cpp
static constexpr double kB_SI =1.38064852e-23;
```


### variable name

```cpp
const std::string name;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000