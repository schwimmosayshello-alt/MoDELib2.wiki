---
title: model::DislocationMobilityEdgeScrew

---

# model::DislocationMobilityEdgeScrew






`#include <DislocationMobilityEdgeScrew.h>`

Inherits from [model::DislocationMobility](Classes/structmodel_1_1_dislocation_mobility.md), [model::StaticID< DislocationMobility >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityEdgeScrew](Classes/structmodel_1_1_dislocation_mobility_edge_screw.md#function-dislocationmobilityedgescrew)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const std::shared_ptr< [DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md) > & edgeMobility_in, const std::shared_ptr< [DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md) > & screwMobility_in) |
| virtual double | **[velocity](Classes/structmodel_1_1_dislocation_mobility_edge_screw.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & xi, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility.md#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md) > & sfg) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md) > | **[edgeMobility](Classes/structmodel_1_1_dislocation_mobility_edge_screw.md#variable-edgemobility)**  |
| const std::shared_ptr< [DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md) > | **[screwMobility](Classes/structmodel_1_1_dislocation_mobility_edge_screw.md#variable-screwmobility)**  |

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

### function DislocationMobilityEdgeScrew

```cpp
DislocationMobilityEdgeScrew(
    const PolycrystallineMaterialBase & material,
    const std::shared_ptr< DislocationMobilityBase > & edgeMobility_in,
    const std::shared_ptr< DislocationMobilityBase > & screwMobility_in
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

### variable edgeMobility

```cpp
const std::shared_ptr< DislocationMobilityBase > edgeMobility;
```


### variable screwMobility

```cpp
const std::shared_ptr< DislocationMobilityBase > screwMobility;
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000