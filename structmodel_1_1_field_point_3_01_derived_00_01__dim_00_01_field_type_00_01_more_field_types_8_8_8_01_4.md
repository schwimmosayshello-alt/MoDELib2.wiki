---
title: model::FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >

---

# model::FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >



 [More...](#detailed-description)


`#include <FieldPoint.h>`

Inherits from [model::FieldPoint< Derived, _dim, MoreFieldTypes... >](Classes/structmodel_1_1_field_point.md), [model::FieldPointBase< Derived, FieldType >](Classes/structmodel_1_1_field_point_base.md), ifdef _MODEL_MPI_ public Eigen::Mapelse public Eigen::Matrix< FieldType::Scalar, FieldType::rows, FieldType::cols >endif

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [FieldPoint](Classes/structmodel_1_1_field_point.md)< Derived, _dim, MoreFieldTypes... >::[VectorDimD](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#typedef-vectordimd) | **[VectorDimD](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#typedef-vectordimd)**  |
| typedef [FieldPointBase](Classes/structmodel_1_1_field_point_base.md)< Derived, FieldType >::[EigenMapType](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#typedef-eigenmaptype) | **[EigenMapType](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#typedef-eigenmaptype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename... T\> <br>| **[FieldPoint](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#function-fieldpoint)**(const bool & enb, const T &... moreEnb) |
| template <typename OtherFieldType \> <br>OtherFieldType::MatrixType | **[field](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#function-field)**() const |
| template <typename OtherFieldType \> <br>[FieldPointBase](Classes/structmodel_1_1_field_point_base.md)< Derived, OtherFieldType > & | **[fieldPointBase](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#function-fieldpointbase)**() |
| template <typename OtherFieldType \> <br>const [FieldPointBase](Classes/structmodel_1_1_field_point_base.md)< Derived, OtherFieldType > & | **[fieldPointBase](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#function-fieldpointbase)**() const |
| void | **[set_mpiID](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md#function-set-mpiid)**(const size_t & k) |

## Additional inherited members

**Public Types inherited from [model::FieldPointBase< Derived, FieldType >](Classes/structmodel_1_1_field_point_base.md)**

|                | Name           |
| -------------- | -------------- |
| enum| **[@30](Classes/structmodel_1_1_field_point_base.md#enum-@30)** { rows} |
| enum| **[@31](Classes/structmodel_1_1_field_point_base.md#enum-@31)** { cols} |
| enum| **[@32](Classes/structmodel_1_1_field_point_base.md#enum-@32)** { DataPerParticle} |
| typedef FieldType::Scalar | **[Scalar](Classes/structmodel_1_1_field_point_base.md#typedef-scalar)**  |
| typedef [FieldPointBase](Classes/structmodel_1_1_field_point_base.md)< Derived, FieldType > | **[FieldPointBaseType](Classes/structmodel_1_1_field_point_base.md#typedef-fieldpointbasetype)**  |
| typedef [EigenMapType](Classes/structmodel_1_1_field_point_base.md#typedef-eigenmaptype) | **[BaseEigenType](Classes/structmodel_1_1_field_point_base.md#typedef-baseeigentype)**  |
| typedef Eigen::Matrix< typename FieldType::Scalar, FieldType::rows, FieldType::cols > | **[BaseEigenType](Classes/structmodel_1_1_field_point_base.md#typedef-baseeigentype)**  |

**Public Functions inherited from [model::FieldPointBase< Derived, FieldType >](Classes/structmodel_1_1_field_point_base.md)**

|                | Name           |
| -------------- | -------------- |
| void | **[resize](Classes/structmodel_1_1_field_point_base.md#function-resize)**(const unsigned int & k, const [Scalar](Classes/structmodel_1_1_field_point_base.md#typedef-scalar) & val =[Scalar](Classes/structmodel_1_1_field_point_base.md#typedef-scalar)()) |
| | **[FieldPointBase](Classes/structmodel_1_1_field_point_base.md#function-fieldpointbase)**(const bool & enb) |
| | **[FieldPointBase](Classes/structmodel_1_1_field_point_base.md#function-fieldpointbase)**(const bool & enb) |
| template <typename OtherDerived \> <br>[FieldPointBaseType](Classes/structmodel_1_1_field_point_base.md#typedef-fieldpointbasetype) & | **[operator=](Classes/structmodel_1_1_field_point_base.md#function-operator=)**(const Eigen::MatrixBase< OtherDerived > & other) |

**Public Attributes inherited from [model::FieldPointBase< Derived, FieldType >](Classes/structmodel_1_1_field_point_base.md)**

|                | Name           |
| -------------- | -------------- |
| const bool | **[enabled](Classes/structmodel_1_1_field_point_base.md#variable-enabled)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [Scalar](Classes/structmodel_1_1_field_point_base.md#typedef-scalar) > | **[resultVector](Classes/structmodel_1_1_field_point_base.md#variable-resultvector)**  |


## Detailed Description

```cpp
template <typename Derived ,
short unsigned int _dim,
typename FieldType ,
typename ... MoreFieldTypes>
struct model::FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >;
```

## Public Types Documentation

### typedef VectorDimD

```cpp
typedef FieldPoint<Derived,_dim,MoreFieldTypes...>::VectorDimD model::FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >::VectorDimD;
```


### typedef EigenMapType

```cpp
typedef FieldPointBase<Derived,FieldType>::EigenMapType model::FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >::EigenMapType;
```


## Public Functions Documentation

### function FieldPoint

```cpp
template <typename... T>
inline FieldPoint(
    const bool & enb,
    const T &... moreEnb
)
```


### function field

```cpp
template <typename OtherFieldType >
inline OtherFieldType::MatrixType field() const
```


### function fieldPointBase

```cpp
template <typename OtherFieldType >
inline FieldPointBase< Derived, OtherFieldType > & fieldPointBase()
```


### function fieldPointBase

```cpp
template <typename OtherFieldType >
inline const FieldPointBase< Derived, OtherFieldType > & fieldPointBase() const
```


### function set_mpiID

```cpp
inline void set_mpiID(
    const size_t & k
)
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000