---

![Diagram](images/structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4__inherit__graph.jpg)
title: model::PointSource< Derived, _dim >

---

# model::PointSource< Derived, _dim >



 [More...](#detailed-description)


`#include <PointSource.h>`

Inherits from SpatialCellParticle< Derived, _dim >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef SpatialCellParticle< Derived, _dim > | **[SpatialCellParticleType](structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4#typedef-spatialcellparticletype)**  |
| typedef SpatialCellParticleType::VectorDimD | **[VectorDimD](structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4#typedef-vectordimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PointSource](structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4#function-pointsource)**(const [VectorDimD](structmodel_1_1_point_source_3_01_derived_00_01__dim_01_4#typedef-vectordimd) & Pin) |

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


Pinthe position of this [PointSource](structmodel_1_1_point_source) Constructor initializes SpatialCellParticle


-------------------------------

Updated on 2026-10-02 at 16:59:02 +0000
