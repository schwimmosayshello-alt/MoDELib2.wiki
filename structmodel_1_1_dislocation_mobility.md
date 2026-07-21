---
title: model::DislocationMobility

---

# model::DislocationMobility






`#include <DislocationMobility.h>`

Inherits from [model::StaticID< DislocationMobility >](Classes/classmodel_1_1_static_i_d.md)

Inherited by [model::DislocationMobilityEdgeScrew](Classes/structmodel_1_1_dislocation_mobility_edge_screw.md), [model::DislocationMobilityInterpolated](Classes/structmodel_1_1_dislocation_mobility_interpolated.md), [model::DislocationMobilityPy](Classes/structmodel_1_1_dislocation_mobility_py.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md#function-dislocationmobility)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name_in) |
| virtual | **[~DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md#function-~dislocationmobility)**() |
| virtual double | **[velocity](Classes/structmodel_1_1_dislocation_mobility.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & , const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md) > & sfg) const =0 |
| double | **[velocity](Classes/structmodel_1_1_dislocation_mobility.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & xi, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & n, const double & T) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[name](Classes/structmodel_1_1_dislocation_mobility.md#variable-name)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< DislocationMobility >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< DislocationMobility >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Public Types Documentation

### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,3,3> model::DislocationMobility::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::DislocationMobility::VectorDim;
```


## Public Functions Documentation

### function DislocationMobility

```cpp
DislocationMobility(
    const std::string & name_in
)
```


### function ~DislocationMobility

```cpp
inline virtual ~DislocationMobility()
```


### function velocity

```cpp
virtual double velocity(
    const MatrixDim & S,
    const VectorDim & b,
    const VectorDim & ,
    const VectorDim & n,
    const double & T,
    const double & dL,
    const double & dt,
    const std::shared_ptr< StochasticForceGenerator > & sfg
) const =0
```


**Reimplemented by**: [model::DislocationMobilityEdgeScrew::velocity](Classes/structmodel_1_1_dislocation_mobility_edge_screw.md#function-velocity), [model::DislocationMobilityInterpolated::velocity](Classes/structmodel_1_1_dislocation_mobility_interpolated.md#function-velocity), [model::DislocationMobilityPy::velocity](Classes/structmodel_1_1_dislocation_mobility_py.md#function-velocity)


### function velocity

```cpp
double velocity(
    const MatrixDim & S,
    const VectorDim & b,
    const VectorDim & xi,
    const VectorDim & n,
    const double & T
) const
```


## Public Attributes Documentation

### variable name

```cpp
const std::string name;
```


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000