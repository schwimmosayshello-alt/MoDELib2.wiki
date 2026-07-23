---
title: model::FieldBase

---

# model::FieldBase



 [More...](#detailed-description)


`#include <FieldBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@28](Classes/structmodel_1_1_field_base.md#enum-@28)** { rows =_rows} |
| enum| **[@29](Classes/structmodel_1_1_field_base.md#enum-@29)** { cols =_cols} |
| typedef _Scalar | **[Scalar](Classes/structmodel_1_1_field_base.md#typedef-scalar)**  |
| typedef Eigen::Matrix< [Scalar](Classes/structmodel_1_1_field_base.md#typedef-scalar), [rows](Classes/structmodel_1_1_field_base.md#enumvalue-rows), [cols](Classes/structmodel_1_1_field_base.md#enumvalue-cols) > | **[MatrixType](Classes/structmodel_1_1_field_base.md#typedef-matrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename ParticleType \> <br>[MatrixType](Classes/structmodel_1_1_field_base.md#typedef-matrixtype) | **[addSourceContribution](Classes/structmodel_1_1_field_base.md#function-addsourcecontribution)**(const ParticleType & ) |

## Detailed Description

```cpp
template <typename _Scalar ,
int _rows,
int _cols>
struct model::FieldBase;
```

## Public Types Documentation

### enum @28

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| rows | =_rows|   |




### enum @29

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| cols | =_cols|   |




### typedef Scalar

```cpp
typedef _Scalar model::FieldBase< _Scalar, _rows, _cols >::Scalar;
```


### typedef MatrixType

```cpp
typedef Eigen::Matrix<Scalar,rows,cols> model::FieldBase< _Scalar, _rows, _cols >::MatrixType;
```


## Public Functions Documentation

### function addSourceContribution

```cpp
template <typename ParticleType >
static inline MatrixType addSourceContribution(
    const ParticleType & 
)
```


-------------------------------

Updated on 2026-07-23 at 17:57:59 +0000