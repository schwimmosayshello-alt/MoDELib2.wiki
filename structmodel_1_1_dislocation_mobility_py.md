---

![Diagram](images/structmodel_1_1_dislocation_mobility_py__inherit__graph.jpg)
title: model::DislocationMobilityPy

---

# model::DislocationMobilityPy






`#include <DislocationMobilityPy.h>`

Inherits from [model::DislocationMobility](structmodel_1_1_dislocation_mobility), [model::StaticID< DislocationMobility >](classmodel_1_1_static_i_d)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_dislocation_mobility_py#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_dislocation_mobility_py#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityPy](structmodel_1_1_dislocation_mobility_py#function-dislocationmobilitypy)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [std::string](triangle_8cpp#variable-string) & pyModuleName_in) |
| virtual double | **[velocity](structmodel_1_1_dislocation_mobility_py#function-velocity)**(const [MatrixDim](structmodel_1_1_dislocation_mobility#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & xi, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](structmodel_1_1_stochastic_force_generator) > & sfg) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](structmodel_1_1_dislocation_mobility_py#variable-kb-si)**  |
| const double | **[kB](structmodel_1_1_dislocation_mobility_py#variable-kb)**  |
| const double | **[mu_SI](structmodel_1_1_dislocation_mobility_py#variable-mu-si)**  |
| const double | **[Tm](structmodel_1_1_dislocation_mobility_py#variable-tm)**  |
| const double | **[cs](structmodel_1_1_dislocation_mobility_py#variable-cs)**  |
| const [std::string](triangle_8cpp#variable-string) | **[pyModuleName](structmodel_1_1_dislocation_mobility_py#variable-pymodulename)**  |
| pybind11::module | **[pyModule](structmodel_1_1_dislocation_mobility_py#variable-pymodule)**  |

## Additional inherited members

**Public Functions inherited from [model::DislocationMobility](structmodel_1_1_dislocation_mobility)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobility](structmodel_1_1_dislocation_mobility#function-dislocationmobility)**(const [std::string](triangle_8cpp#variable-string) & name_in) |
| virtual | **[~DislocationMobility](structmodel_1_1_dislocation_mobility#function-~dislocationmobility)**() |

**Public Attributes inherited from [model::DislocationMobility](structmodel_1_1_dislocation_mobility)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[name](structmodel_1_1_dislocation_mobility#variable-name)**  |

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
typedef Eigen::Matrix<double,3,3> model::DislocationMobilityPy::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::DislocationMobilityPy::VectorDim;
```


## Public Functions Documentation

### function DislocationMobilityPy

```cpp
DislocationMobilityPy(
    const PolycrystallineMaterialBase & material,
    const std::string & pyModuleName_in
)
```


### function velocity

```cpp
virtual double velocity(
    const MatrixDim & S,
    const VectorDim & b,
    const VectorDim & xi,
    const VectorDim & n,
    const double & T,
    const double & dL,
    const double & dt,
    const std::shared_ptr< StochasticForceGenerator > & sfg
) const override
```


**Reimplements**: [model::DislocationMobility::velocity](structmodel_1_1_dislocation_mobility#function-velocity)


## Public Attributes Documentation

### variable kB_SI

```cpp
static constexpr double kB_SI =1.38064852e-23;
```


### variable kB

```cpp
const double kB;
```


### variable mu_SI

```cpp
const double mu_SI;
```


### variable Tm

```cpp
const double Tm;
```


### variable cs

```cpp
const double cs;
```


### variable pyModuleName

```cpp
const std::string pyModuleName;
```


### variable pyModule

```cpp
pybind11::module pyModule;
```


-------------------------------

Updated on 2026-07-29 at 15:38:55 +0000
