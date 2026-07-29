---

![Diagram](images/structmodel_1_1_dislocation_mobility_viscous_drag__inherit__graph.jpg)
title: model::DislocationMobilityViscousDrag

---

# model::DislocationMobilityViscousDrag






`#include <DislocationMobilityViscousDrag.h>`

Inherits from [model::DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base), [model::StaticID< DislocationMobilityBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityViscousDrag](structmodel_1_1_dislocation_mobility_viscous_drag#function-dislocationmobilityviscousdrag)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const double & B0_SI, const double & B1_SI) |
| virtual double | **[velocity](structmodel_1_1_dislocation_mobility_viscous_drag#function-velocity)**(const [MatrixDim](structmodel_1_1_dislocation_mobility_base#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](structmodel_1_1_stochastic_force_generator) > & sfg) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[kB](structmodel_1_1_dislocation_mobility_viscous_drag#variable-kb)**  |
| const double | **[B0](structmodel_1_1_dislocation_mobility_viscous_drag#variable-b0)**  |
| const double | **[B1](structmodel_1_1_dislocation_mobility_viscous_drag#variable-b1)**  |

## Additional inherited members

**Public Types inherited from [model::DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_dislocation_mobility_base#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim)**  |

**Public Functions inherited from [model::DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base#function-dislocationmobilitybase)**(const [std::string](triangle_8cpp#variable-string) & name_in) |
| virtual | **[~DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base#function-~dislocationmobilitybase)**() |

**Public Attributes inherited from [model::DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](structmodel_1_1_dislocation_mobility_base#variable-kb-si)**  |
| const [std::string](triangle_8cpp#variable-string) | **[name](structmodel_1_1_dislocation_mobility_base#variable-name)**  |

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


**Reimplements**: [model::DislocationMobilityBase::velocity](structmodel_1_1_dislocation_mobility_base#function-velocity)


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

Updated on 2026-07-29 at 15:53:54 +0000
