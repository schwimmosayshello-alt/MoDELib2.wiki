---

![Diagram](images/structmodel_1_1_field_point_base__inherit__graph.jpg)
title: model::FieldPointBase
summary: A class template that contains the underlying FieldType data of the Derived particle. 

---

# model::FieldPointBase



[A](class_a) class template that contains the underlying FieldType data of the Derived particle.  [More...](#detailed-description)


`#include <FieldPointBase.h>`

Inherits from ifdef _MODEL_MPI_ public Eigen::Mapelse public Eigen::Matrix< FieldType::Scalar, FieldType::rows, FieldType::cols >endif

Inherited by [model::FieldPoint< Derived, _dim, FieldType, MoreFieldTypes... >](structmodel_1_1_field_point_3_01_derived_00_01__dim_00_01_field_type_00_01_more_field_types_8_8_8_01_4)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@30](structmodel_1_1_field_point_base#enum-@30)** { rows =FieldType::rows} |
| enum| **[@31](structmodel_1_1_field_point_base#enum-@31)** { cols =FieldType::cols} |
| enum| **[@32](structmodel_1_1_field_point_base#enum-@32)** { DataPerParticle =rows*cols} |
| typedef FieldType::Scalar | **[Scalar](structmodel_1_1_field_point_base#typedef-scalar)**  |
| typedef [FieldPointBase](structmodel_1_1_field_point_base)< Derived, FieldType > | **[FieldPointBaseType](structmodel_1_1_field_point_base#typedef-fieldpointbasetype)**  |
| typedef Eigen::Map< Eigen::Matrix< typename FieldType::Scalar, FieldType::rows, FieldType::cols > > | **[EigenMapType](structmodel_1_1_field_point_base#typedef-eigenmaptype)**  |
| typedef [EigenMapType](structmodel_1_1_field_point_base#typedef-eigenmaptype) | **[BaseEigenType](structmodel_1_1_field_point_base#typedef-baseeigentype)**  |
| typedef Eigen::Matrix< typename FieldType::Scalar, FieldType::rows, FieldType::cols > | **[BaseEigenType](structmodel_1_1_field_point_base#typedef-baseeigentype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[resize](structmodel_1_1_field_point_base#function-resize)**(const unsigned int & k, const [Scalar](structmodel_1_1_field_point_base#typedef-scalar) & val =[Scalar](structmodel_1_1_field_point_base#typedef-scalar)()) |
| void | **[set_mpiID](structmodel_1_1_field_point_base#function-set-mpiid)**(const size_t & k) |
| | **[FieldPointBase](structmodel_1_1_field_point_base#function-fieldpointbase)**(const bool & enb) |
| | **[FieldPointBase](structmodel_1_1_field_point_base#function-fieldpointbase)**(const bool & enb) |
| template <typename OtherDerived \> <br>[FieldPointBaseType](structmodel_1_1_field_point_base#typedef-fieldpointbasetype) & | **[operator=](structmodel_1_1_field_point_base#function-operator=)**(const Eigen::MatrixBase< OtherDerived > & other) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const bool | **[enabled](structmodel_1_1_field_point_base#variable-enabled)**  |
| [std::vector](infinite_displacement_8m#function-vector)< [Scalar](structmodel_1_1_field_point_base#typedef-scalar) > | **[resultVector](structmodel_1_1_field_point_base#variable-resultvector)**  |

## Detailed Description

```cpp
template <typename Derived ,
typename FieldType >
struct model::FieldPointBase;
```

[A](class_a) class template that contains the underlying FieldType data of the Derived particle. 

If MPI is not used, the data is stored locally in the base class Eigen::Matrix<scalar,rows,cols>.

In case that MPI is used, the underlying data is not stored with the object but is delocalized to a static vector that can efficiently be syncronized using MPI_Allgatherv. However, the base data is conveniently used as regular [Eigen](namespace_eigen) object via the Eigen::Map class. 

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

Updated on 2026-07-29 at 15:38:56 +0000
