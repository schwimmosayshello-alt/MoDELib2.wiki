---

![Diagram](images/structmodel_1_1_dislocation_mobility_edge_screw__inherit__graph.jpg)
title: model::DislocationMobilityEdgeScrew

---

# model::DislocationMobilityEdgeScrew






`#include <DislocationMobilityEdgeScrew.h>`

Inherits from [model::DislocationMobility](structmodel_1_1_dislocation_mobility), [model::StaticID< DislocationMobility >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityEdgeScrew](structmodel_1_1_dislocation_mobility_edge_screw#function-dislocationmobilityedgescrew)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const std::shared_ptr< [DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base) > & edgeMobility_in, const std::shared_ptr< [DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base) > & screwMobility_in) |
| virtual double | **[velocity](structmodel_1_1_dislocation_mobility_edge_screw#function-velocity)**(const [MatrixDim](structmodel_1_1_dislocation_mobility#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & xi, const [VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](structmodel_1_1_stochastic_force_generator) > & sfg) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base) > | **[edgeMobility](structmodel_1_1_dislocation_mobility_edge_screw#variable-edgemobility)**  |
| const std::shared_ptr< [DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base) > | **[screwMobility](structmodel_1_1_dislocation_mobility_edge_screw#variable-screwmobility)**  |

## Additional inherited members

**Public Types inherited from [model::DislocationMobility](structmodel_1_1_dislocation_mobility)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_dislocation_mobility#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_dislocation_mobility#typedef-vectordim)**  |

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


**Reimplements**: [model::DislocationMobility::velocity](structmodel_1_1_dislocation_mobility#function-velocity)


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

Updated on 2026-08-20 at 20:47:03 +0000
