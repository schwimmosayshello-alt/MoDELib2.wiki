---

![Diagram](images/structmodel_1_1_field_base__coll__graph.jpg)
title: model::FieldBase

---

# model::FieldBase



 [More...](#detailed-description)


`#include <FieldBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@28](structmodel_1_1_field_base#enum-@28)** { rows =_rows} |
| enum| **[@29](structmodel_1_1_field_base#enum-@29)** { cols =_cols} |
| typedef _Scalar | **[Scalar](structmodel_1_1_field_base#typedef-scalar)**  |
| typedef Eigen::Matrix< [Scalar](structmodel_1_1_field_base#typedef-scalar), [rows](structmodel_1_1_field_base#enumvalue-rows), [cols](structmodel_1_1_field_base#enumvalue-cols) > | **[MatrixType](structmodel_1_1_field_base#typedef-matrixtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename ParticleType \> <br>[MatrixType](structmodel_1_1_field_base#typedef-matrixtype) | **[addSourceContribution](structmodel_1_1_field_base#function-addsourcecontribution)**(const ParticleType & ) |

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

Updated on 2026-07-29 at 15:38:56 +0000
