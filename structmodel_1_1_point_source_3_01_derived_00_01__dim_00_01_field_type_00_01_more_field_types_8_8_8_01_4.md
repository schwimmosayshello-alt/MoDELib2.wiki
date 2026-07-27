---
title: model::PointSource< Derived, _dim, FieldType, MoreFieldTypes... >

---

# model::PointSource< Derived, _dim, FieldType, MoreFieldTypes... >



 [More...](#detailed-description)


`#include <PointSource.h>`

Inherits from [model::PointSource< Derived, _dim, MoreFieldTypes... >](Classes/structmodel_1_1_point_source.md), [model::SingleSourcePoint< Derived, FieldType >](Classes/structmodel_1_1_single_source_point.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [PointSource](Classes/structmodel_1_1_point_source.md)< Derived, _dim, MoreFieldTypes... >::[VectorDimD](Classes/structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#typedef-vectordimd) | **[VectorDimD](Classes/structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#typedef-vectordimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename... T\> <br>| **[PointSource](Classes/structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#function-pointsource)**(const [VectorDimD](Classes/structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#typedef-vectordimd) & Pin, const bool & enb, const T &... moreEnb) |

## Additional inherited members

**Public Functions inherited from [model::SingleSourcePoint< Derived, FieldType >](Classes/structmodel_1_1_single_source_point.md)**

|                | Name           |
| -------------- | -------------- |
| | **[SingleSourcePoint](Classes/structmodel_1_1_single_source_point.md#function-singlesourcepoint)**(const bool & enb) |

**Public Attributes inherited from [model::SingleSourcePoint< Derived, FieldType >](Classes/structmodel_1_1_single_source_point.md)**

|                | Name           |
| -------------- | -------------- |
| bool | **[enabled](Classes/structmodel_1_1_single_source_point.md#variable-enabled)**  |


## Detailed Description

```cpp
template <typename Derived ,
short unsigned int _dim,
typename FieldType ,
typename ... MoreFieldTypes>
struct model::PointSource< Derived, _dim, FieldType, MoreFieldTypes... >;
```

## Public Types Documentation

### typedef VectorDimD

```cpp
typedef PointSource<Derived,_dim,MoreFieldTypes...>::VectorDimD model::PointSource< Derived, _dim, FieldType, MoreFieldTypes... >::VectorDimD;
```


## Public Functions Documentation

### function PointSource

```cpp
template <typename... T>
inline PointSource(
    const VectorDimD & Pin,
    const bool & enb,
    const T &... moreEnb
)
```


Pinthe position of this [PointSource](Classes/structmodel_1_1_point_source.md) Constructor initializes SpatialCellParticle


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000