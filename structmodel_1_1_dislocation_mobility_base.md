---

![Diagram](images/structmodel_1_1_dislocation_mobility_base__inherit__graph.jpg)
title: model::DislocationMobilityBase

---

# model::DislocationMobilityBase






`#include <DislocationMobilityBase.h>`

Inherits from [model::StaticID< DislocationMobilityBase >](classmodel_1_1_static_i_d)

Inherited by [model::DislocationMobilityKinkPair](structmodel_1_1_dislocation_mobility_kink_pair), [model::DislocationMobilityViscousDrag](structmodel_1_1_dislocation_mobility_viscous_drag)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_dislocation_mobility_base#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base#function-dislocationmobilitybase)**(const [std::string](triangle_8cpp#variable-string) & name_in) |
| virtual | **[~DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base#function-~dislocationmobilitybase)**() |
| virtual double | **[velocity](structmodel_1_1_dislocation_mobility_base#function-velocity)**(const [MatrixDim](structmodel_1_1_dislocation_mobility_base#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](structmodel_1_1_stochastic_force_generator) > & sfg) const =0 |
| double | **[velocity](structmodel_1_1_dislocation_mobility_base#function-velocity)**(const [MatrixDim](structmodel_1_1_dislocation_mobility_base#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim) & n, const double & T) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](structmodel_1_1_dislocation_mobility_base#variable-kb-si)**  |
| const [std::string](triangle_8cpp#variable-string) | **[name](structmodel_1_1_dislocation_mobility_base#variable-name)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< DislocationMobilityBase >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< DislocationMobilityBase >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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


**Reimplemented by**: [model::DislocationMobilityKinkPair::velocity](structmodel_1_1_dislocation_mobility_kink_pair#function-velocity), [model::DislocationMobilityViscousDrag::velocity](structmodel_1_1_dislocation_mobility_viscous_drag#function-velocity)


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

Updated on 2026-08-28 at 15:28:56 +0000
