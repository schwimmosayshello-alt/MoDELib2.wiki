---
title: model::DislocationMobilityViscousDrag

---

# model::DislocationMobilityViscousDrag






`#include <DislocationMobilityViscousDrag.h>`

Inherits from [model::DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md), [model::StaticID< DislocationMobilityBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityViscousDrag](Classes/structmodel_1_1_dislocation_mobility_viscous_drag.md#function-dislocationmobilityviscousdrag)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const double & B0_SI, const double & B1_SI) |
| virtual double | **[velocity](Classes/structmodel_1_1_dislocation_mobility_viscous_drag.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md) > & sfg) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[kB](Classes/structmodel_1_1_dislocation_mobility_viscous_drag.md#variable-kb)**  |
| const double | **[B0](Classes/structmodel_1_1_dislocation_mobility_viscous_drag.md#variable-b0)**  |
| const double | **[B1](Classes/structmodel_1_1_dislocation_mobility_viscous_drag.md#variable-b1)**  |

## Additional inherited members

**Public Types inherited from [model::DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim)**  |

**Public Functions inherited from [model::DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md#function-dislocationmobilitybase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name_in) |
| virtual | **[~DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md#function-~dislocationmobilitybase)**() |

**Public Attributes inherited from [model::DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](Classes/structmodel_1_1_dislocation_mobility_base.md#variable-kb-si)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[name](Classes/structmodel_1_1_dislocation_mobility_base.md#variable-name)**  |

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


## Public Functions Documentation

### function DislocationMobilityViscousDrag

```cpp
DislocationMobilityViscousDrag(
    const PolycrystallineMaterialBase & material,
    const double & B0_SI,
    const double & B1_SI
)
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
) const override
```


**Reimplements**: [model::DislocationMobilityBase::velocity](Classes/structmodel_1_1_dislocation_mobility_base.md#function-velocity)


## Public Attributes Documentation

### variable kB

```cpp
const double kB;
```


### variable B0

```cpp
const double B0;
```


### variable B1

```cpp
const double B1;
```


-------------------------------

Updated on 2026-07-21 at 19:07:54 +0000