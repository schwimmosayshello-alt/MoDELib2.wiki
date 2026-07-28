---
title: model::DislocationMobilityPy

---

# model::DislocationMobilityPy






`#include <DislocationMobilityPy.h>`

Inherits from [model::DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md), [model::StaticID< DislocationMobility >](Classes/classmodel_1_1_static_i_d.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_dislocation_mobility_py.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_mobility_py.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityPy](Classes/structmodel_1_1_dislocation_mobility_py.md#function-dislocationmobilitypy)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [std::string](Files/triangle_8cpp.md#variable-string) & pyModuleName_in) |
| virtual double | **[velocity](Classes/structmodel_1_1_dislocation_mobility_py.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & xi, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md) > & sfg) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](Classes/structmodel_1_1_dislocation_mobility_py.md#variable-kb-si)**  |
| const double | **[kB](Classes/structmodel_1_1_dislocation_mobility_py.md#variable-kb)**  |
| const double | **[mu_SI](Classes/structmodel_1_1_dislocation_mobility_py.md#variable-mu-si)**  |
| const double | **[Tm](Classes/structmodel_1_1_dislocation_mobility_py.md#variable-tm)**  |
| const double | **[cs](Classes/structmodel_1_1_dislocation_mobility_py.md#variable-cs)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[pyModuleName](Classes/structmodel_1_1_dislocation_mobility_py.md#variable-pymodulename)**  |
| pybind11::module | **[pyModule](Classes/structmodel_1_1_dislocation_mobility_py.md#variable-pymodule)**  |

## Additional inherited members

**Public Functions inherited from [model::DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md#function-dislocationmobility)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name_in) |
| virtual | **[~DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md#function-~dislocationmobility)**() |

**Public Attributes inherited from [model::DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[name](Classes/structmodel_1_1_dislocation_mobility.md#variable-name)**  |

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


**Reimplements**: [model::DislocationMobility::velocity](Classes/structmodel_1_1_dislocation_mobility.md#function-velocity)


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

Updated on 2026-07-28 at 15:02:37 +0000