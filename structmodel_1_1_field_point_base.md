---
title: model::FieldPointBase
summary: A class template that contains the underlying FieldType data of the Derived particle. 

---

# model::FieldPointBase



[A](Classes/class_a.md) class template that contains the underlying FieldType data of the Derived particle.  [More...](#detailed-description)


`#include <FieldPointBase.h>`

Inherits from ifdef _MODEL_MPI_ public Eigen::Mapelse public Eigen::Matrix< FieldType::Scalar, FieldType::rows, FieldType::cols >endif

Inherited by [model::FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@30](Classes/structmodel_1_1_field_point_base.md#enum-@30)** { rows =FieldType::rows} |
| enum| **[@31](Classes/structmodel_1_1_field_point_base.md#enum-@31)** { cols =FieldType::cols} |
| enum| **[@32](Classes/structmodel_1_1_field_point_base.md#enum-@32)** { DataPerParticle =rows*cols} |
| typedef FieldType::Scalar | **[Scalar](Classes/structmodel_1_1_field_point_base.md#typedef-scalar)**  |
| typedef [FieldPointBase](Classes/structmodel_1_1_field_point_base.md)< Derived, FieldType > | **[FieldPointBaseType](Classes/structmodel_1_1_field_point_base.md#typedef-fieldpointbasetype)**  |
| typedef Eigen::Map< Eigen::Matrix< typename FieldType::Scalar, FieldType::rows, FieldType::cols > > | **[EigenMapType](Classes/structmodel_1_1_field_point_base.md#typedef-eigenmaptype)**  |
| typedef [EigenMapType](Classes/structmodel_1_1_field_point_base.md#typedef-eigenmaptype) | **[BaseEigenType](Classes/structmodel_1_1_field_point_base.md#typedef-baseeigentype)**  |
| typedef Eigen::Matrix< typename FieldType::Scalar, FieldType::rows, FieldType::cols > | **[BaseEigenType](Classes/structmodel_1_1_field_point_base.md#typedef-baseeigentype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[resize](Classes/structmodel_1_1_field_point_base.md#function-resize)**(const unsigned int & k, const [Scalar](Classes/structmodel_1_1_field_point_base.md#typedef-scalar) & val =[Scalar](Classes/structmodel_1_1_field_point_base.md#typedef-scalar)()) |
| void | **[set_mpiID](Classes/structmodel_1_1_field_point_base.md#function-set-mpiid)**(const size_t & k) |
| | **[FieldPointBase](Classes/structmodel_1_1_field_point_base.md#function-fieldpointbase)**(const bool & enb) |
| | **[FieldPointBase](Classes/structmodel_1_1_field_point_base.md#function-fieldpointbase)**(const bool & enb) |
| template <typename OtherDerived \> <br>[FieldPointBaseType](Classes/structmodel_1_1_field_point_base.md#typedef-fieldpointbasetype) & | **[operator=](Classes/structmodel_1_1_field_point_base.md#function-operator=)**(const Eigen::MatrixBase< OtherDerived > & other) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const bool | **[enabled](Classes/structmodel_1_1_field_point_base.md#variable-enabled)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [Scalar](Classes/structmodel_1_1_field_point_base.md#typedef-scalar) > | **[resultVector](Classes/structmodel_1_1_field_point_base.md#variable-resultvector)**  |

## Detailed Description

```cpp
template <typename Derived ,
typename FieldType >
struct model::FieldPointBase;
```

[A](Classes/class_a.md) class template that contains the underlying FieldType data of the Derived particle. 

If MPI is not used, the data is stored locally in the base class Eigen::Matrix<scalar,rows,cols>.

In case that MPI is used, the underlying data is not stored with the object but is delocalized to a static vector that can efficiently be syncronized using MPI_Allgatherv. However, the base data is conveniently used as regular [Eigen](Namespaces/namespace_eigen.md) object via the Eigen::Map class. 

## Public Types Documentation

### enum @30

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| rows | =FieldType::rows|   |




### enum @31

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| cols | =FieldType::cols|   |




### enum @32

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| DataPerParticle | =rows*cols|   |




### typedef Scalar

```cpp
typedef FieldType::Scalar model::FieldPointBase< Derived, FieldType >::Scalar;
```


### typedef FieldPointBaseType

```cpp
typedef FieldPointBase<Derived,FieldType> model::FieldPointBase< Derived, FieldType >::FieldPointBaseType;
```


### typedef EigenMapType

```cpp
typedef Eigen::Map<Eigen::Matrix<typename FieldType::Scalar,FieldType::rows,FieldType::cols> > model::FieldPointBase< Derived, FieldType >::EigenMapType;
```


### typedef BaseEigenType

```cpp
typedef EigenMapType model::FieldPointBase< Derived, FieldType >::BaseEigenType;
```


### typedef BaseEigenType

```cpp
typedef Eigen::Matrix<typename FieldType::Scalar,FieldType::rows,FieldType::cols> model::FieldPointBase< Derived, FieldType >::BaseEigenType;
```


## Public Functions Documentation

### function resize

```cpp
static inline void resize(
    const unsigned int & k,
    const Scalar & val =Scalar()
)
```


### function set_mpiID

```cpp
inline void set_mpiID(
    const size_t & k
)
```


### function FieldPointBase

```cpp
inline FieldPointBase(
    const bool & enb
)
```


### function FieldPointBase

```cpp
inline FieldPointBase(
    const bool & enb
)
```


### function operator=

```cpp
template <typename OtherDerived >
inline FieldPointBaseType & operator=(
    const Eigen::MatrixBase< OtherDerived > & other
)
```


## Public Attributes Documentation

### variable enabled

```cpp
const bool enabled;
```


### variable resultVector

```cpp
static std::vector< Scalar > resultVector;
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000