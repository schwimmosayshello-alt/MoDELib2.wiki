---
title: model::DislocationMobilityInterpolated

---

# model::DislocationMobilityInterpolated






`#include <DislocationMobilityInterpolated.h>`

Inherits from [model::DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md), [model::StaticID< DislocationMobility >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityInterpolated](Classes/structmodel_1_1_dislocation_mobility_interpolated.md#function-dislocationmobilityinterpolated)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const std::shared_ptr< [InterpolantBase](Classes/classmodel_1_1_interpolant_base.md) > & interpolant_in, const std::map< double, std::shared_ptr< [DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md) >> & mobilityMap_in, const bool & logSpace_in =false) |
| virtual double | **[velocity](Classes/structmodel_1_1_dislocation_mobility_interpolated.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & xi, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md) > & sfg) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [InterpolantBase](Classes/classmodel_1_1_interpolant_base.md) > | **[interpolant](Classes/structmodel_1_1_dislocation_mobility_interpolated.md#variable-interpolant)**  |
| const std::map< double, std::shared_ptr< [DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md) > > | **[mobilityMap](Classes/structmodel_1_1_dislocation_mobility_interpolated.md#variable-mobilitymap)**  |
| const bool | **[logSpace](Classes/structmodel_1_1_dislocation_mobility_interpolated.md#variable-logspace)**  |

## Additional inherited members

**Public Types inherited from [model::DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim)**  |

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


## Public Functions Documentation

### function DislocationMobilityInterpolated

```cpp
DislocationMobilityInterpolated(
    const PolycrystallineMaterialBase & material,
    const std::shared_ptr< InterpolantBase > & interpolant_in,
    const std::map< double, std::shared_ptr< DislocationMobilityBase >> & mobilityMap_in,
    const bool & logSpace_in =false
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

### variable interpolant

```cpp
const std::shared_ptr< InterpolantBase > interpolant;
```


### variable mobilityMap

```cpp
const std::map< double, std::shared_ptr< DislocationMobilityBase > > mobilityMap;
```


### variable logSpace

```cpp
const bool logSpace;
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000