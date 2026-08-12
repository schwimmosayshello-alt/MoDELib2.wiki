---

![Diagram](images/structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4__inherit__graph.jpg)
title: model::PointSource< Derived, _dim, FieldType, MoreFieldTypes... >

---

# model::PointSource< Derived, _dim, FieldType, MoreFieldTypes... >



 [More...](#detailed-description)


`#include <PointSource.h>`

Inherits from [model::PointSource< Derived, _dim, MoreFieldTypes... >](structmodel_1_1_point_source), [model::SingleSourcePoint< Derived, FieldType >](structmodel_1_1_single_source_point)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [PointSource](structmodel_1_1_point_source)< Derived, _dim, MoreFieldTypes... >::[VectorDimD](structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#typedef-vectordimd) | **[VectorDimD](structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#typedef-vectordimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename... T\> <br>| **[PointSource](structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#function-pointsource)**(const [VectorDimD](structmodel_1_1_point_source_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#typedef-vectordimd) & Pin, const bool & enb, const T &... moreEnb) |

## Additional inherited members

**Public Functions inherited from [model::SingleSourcePoint< Derived, FieldType >](structmodel_1_1_single_source_point)**

|                | Name           |
| -------------- | -------------- |
| | **[SingleSourcePoint](structmodel_1_1_single_source_point#function-singlesourcepoint)**(const bool & enb) |

**Public Attributes inherited from [model::SingleSourcePoint< Derived, FieldType >](structmodel_1_1_single_source_point)**

|                | Name           |
| -------------- | -------------- |
| bool | **[enabled](structmodel_1_1_single_source_point#variable-enabled)**  |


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


Pinthe position of this [PointSource](structmodel_1_1_point_source) Constructor initializes SpatialCellParticle


-------------------------------

Updated on 2026-08-12 at 15:59:17 +0000
