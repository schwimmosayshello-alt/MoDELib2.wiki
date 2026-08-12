---

![Diagram](images/structmodel_1_1_dislocation_mobility__inherit__graph.jpg)
title: model::DislocationMobility

---

# model::DislocationMobility






`#include <DislocationMobility.h>`

Inherits from [model::StaticID< DislocationMobility >](classmodel_1_1_static_i_d)

Inherited by [model::DislocationMobilityEdgeScrew](structmodel_1_1_dislocation_mobility_edge_screw), [model::DislocationMobilityInterpolated](structmodel_1_1_dislocation_mobility_interpolated), [model::DislocationMobilityPy](structmodel_1_1_dislocation_mobility_py)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_dislocation_mobility#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobility](structmodel_1_1_dislocation_mobility#function-dislocationmobility)**(const [std::string](triangle_8cpp#variable-string) & name_in) |
| virtual | **[~DislocationMobility](structmodel_1_1_dislocation_mobility#function-~dislocationmobility)**() |
| virtual double | **[velocity](structmodel_1_1_dislocation_mobility#function-velocity)**(const [MatrixDim](structmodel_1_1_dislocation_mobility#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & , const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](structmodel_1_1_stochastic_force_generator) > & sfg) const =0 |
| double | **[velocity](structmodel_1_1_dislocation_mobility#function-velocity)**(const [MatrixDim](structmodel_1_1_dislocation_mobility#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & xi, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & n, const double & T) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[name](structmodel_1_1_dislocation_mobility#variable-name)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< DislocationMobility >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< DislocationMobility >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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


**Reimplemented by**: [model::DislocationMobilityEdgeScrew::velocity](structmodel_1_1_dislocation_mobility_edge_screw#function-velocity), [model::DislocationMobilityInterpolated::velocity](structmodel_1_1_dislocation_mobility_interpolated#function-velocity), [model::DislocationMobilityPy::velocity](structmodel_1_1_dislocation_mobility_py#function-velocity)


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

Updated on 2026-08-12 at 16:21:11 +0000
