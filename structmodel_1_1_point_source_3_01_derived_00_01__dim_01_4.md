---
title: model::PointSource< Derived, _dim >

---

# model::PointSource< Derived, _dim >



 [More...](#detailed-description)


`#include <PointSource.h>`

Inherits from SpatialCellParticle< Derived, _dim >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef SpatialCellParticle< Derived, _dim > | **[SpatialCellParticleType](Classes/structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4.md#typedef-spatialcellparticletype)**  |
| typedef SpatialCellParticleType::VectorDimD | **[VectorDimD](Classes/structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4.md#typedef-vectordimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PointSource](Classes/structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4.md#function-pointsource)**(const [VectorDimD](Classes/structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4.md#typedef-vectordimd) & Pin) |

## Detailed Description

```cpp
template <typename Derived ,
short unsigned int _dim>
struct model::PointSource< Derived, _dim >;
```

## Public Types Documentation

### typedef SpatialCellParticleType

```cpp
typedef SpatialCellParticle<Derived,_dim> model::PointSource< Derived, _dim >::SpatialCellParticleType;
```


### typedef VectorDimD

```cpp
typedef SpatialCellParticleType::VectorDimD model::PointSource< Derived, _dim >::VectorDimD;
```


## Public Functions Documentation

### function PointSource

```cpp
inline PointSource(
    const VectorDimD & Pin
)
```


Pinthe position of this [PointSource](Classes/structmodel_1_1_point_source.md) Constructor initializes SpatialCellParticle


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000