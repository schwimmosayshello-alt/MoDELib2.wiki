---

![Diagram](images/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4__inherit__graph.jpg)
title: model::FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >

---

# model::FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >



 [More...](#detailed-description)


`#include <FieldPoint.h>`

Inherits from [model::FieldPoint< Derived, _dim, MoreFieldTypes... >](structmodel_1_1_field_point), [model::FieldPointBase< Derived, FieldType >](structmodel_1_1_field_point_base), ifdef _MODEL_MPI_ public Eigen::Mapelse public Eigen::Matrix< FieldType::Scalar, FieldType::rows, FieldType::cols >endif

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [FieldPoint](structmodel_1_1_field_point)< Derived, _dim, MoreFieldTypes... >::[VectorDimD](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#typedef-vectordimd) | **[VectorDimD](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#typedef-vectordimd)**  |
| typedef [FieldPointBase](structmodel_1_1_field_point_base)< Derived, FieldType >::[EigenMapType](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#typedef-eigenmaptype) | **[EigenMapType](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#typedef-eigenmaptype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename... T\> <br>| **[FieldPoint](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#function-fieldpoint)**(const bool & enb, const T &... moreEnb) |
| template <typename OtherFieldType \> <br>OtherFieldType::MatrixType | **[field](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#function-field)**() const |
| template <typename OtherFieldType \> <br>[FieldPointBase](structmodel_1_1_field_point_base)< Derived, OtherFieldType > & | **[fieldPointBase](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#function-fieldpointbase)**() |
| template <typename OtherFieldType \> <br>const [FieldPointBase](structmodel_1_1_field_point_base)< Derived, OtherFieldType > & | **[fieldPointBase](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#function-fieldpointbase)**() const |
| void | **[set_mpiID](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4#function-set-mpiid)**(const size_t & k) |

## Additional inherited members

**Public Types inherited from [model::FieldPointBase< Derived, FieldType >](structmodel_1_1_field_point_base)**

|                | Name           |
| -------------- | -------------- |
| enum| **[@30](structmodel_1_1_field_point_base#enum-@30)** { rows} |
| enum| **[@31](structmodel_1_1_field_point_base#enum-@31)** { cols} |
| enum| **[@32](structmodel_1_1_field_point_base#enum-@32)** { DataPerParticle} |
| typedef FieldType::Scalar | **[Scalar](structmodel_1_1_field_point_base#typedef-scalar)**  |
| typedef [FieldPointBase](structmodel_1_1_field_point_base)< Derived, FieldType > | **[FieldPointBaseType](structmodel_1_1_field_point_base#typedef-fieldpointbasetype)**  |
| typedef [EigenMapType](structmodel_1_1_field_point_base#typedef-eigenmaptype) | **[BaseEigenType](structmodel_1_1_field_point_base#typedef-baseeigentype)**  |
| typedef Eigen::Matrix< typename FieldType::Scalar, FieldType::rows, FieldType::cols > | **[BaseEigenType](structmodel_1_1_field_point_base#typedef-baseeigentype)**  |

**Public Functions inherited from [model::FieldPointBase< Derived, FieldType >](structmodel_1_1_field_point_base)**

|                | Name           |
| -------------- | -------------- |
| void | **[resize](structmodel_1_1_field_point_base#function-resize)**(const unsigned int & k, const [Scalar](structmodel_1_1_field_point_base#typedef-scalar) & val =[Scalar](structmodel_1_1_field_point_base#typedef-scalar)()) |
| | **[FieldPointBase](structmodel_1_1_field_point_base#function-fieldpointbase)**(const bool & enb) |
| | **[FieldPointBase](structmodel_1_1_field_point_base#function-fieldpointbase)**(const bool & enb) |
| template <typename OtherDerived \> <br>[FieldPointBaseType](structmodel_1_1_field_point_base#typedef-fieldpointbasetype) & | **[operator=](structmodel_1_1_field_point_base#function-operator=)**(const Eigen::MatrixBase< OtherDerived > & other) |

**Public Attributes inherited from [model::FieldPointBase< Derived, FieldType >](structmodel_1_1_field_point_base)**

|                | Name           |
| -------------- | -------------- |
| const bool | **[enabled](structmodel_1_1_field_point_base#variable-enabled)**  |
| [std::vector](infinite_displacement_8m#function-vector)< [Scalar](structmodel_1_1_field_point_base#typedef-scalar) > | **[resultVector](structmodel_1_1_field_point_base#variable-resultvector)**  |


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

Updated on 2026-07-29 at 15:53:54 +0000
