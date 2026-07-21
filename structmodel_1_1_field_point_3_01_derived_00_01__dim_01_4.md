---
title: model::FieldPoint< Derived, _dim >

---

# model::FieldPoint< Derived, _dim >



 [More...](#detailed-description)


`#include <FieldPoint.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef SpatialCellObserver< Derived, _dim > | **[SpatialCellObserverType](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4.md#typedef-spatialcellobservertype)**  |
| typedef SpatialCellObserverType::VectorDimD | **[VectorDimD](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4.md#typedef-vectordimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const size_t & | **[mpiID](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4.md#function-mpiid)**() const |
| void | **[set_mpiID](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4.md#function-set-mpiid)**(const size_t & k) |
| template <typename SourcePointType \> <br>SpatialCellObserver< SourcePointType, _dim >::CellMapType | **[neighborCells](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4.md#function-neighborcells)**() const |
| template <typename SourcePointType \> <br>SpatialCellObserver< SourcePointType, _dim >::CellMapType | **[farCells](Classes/structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4.md#function-farcells)**() const |

## Detailed Description

```cpp
template <typename Derived ,
short unsigned int _dim>
struct model::FieldPoint< Derived, _dim >;
```

## Public Types Documentation

### typedef SpatialCellObserverType

```cpp
typedef SpatialCellObserver<Derived,_dim> model::FieldPoint< Derived, _dim >::SpatialCellObserverType;
```


### typedef VectorDimD

```cpp
typedef SpatialCellObserverType::VectorDimD model::FieldPoint< Derived, _dim >::VectorDimD;
```


## Public Functions Documentation

### function mpiID

```cpp
inline const size_t & mpiID() const
```


### function set_mpiID

```cpp
inline void set_mpiID(
    const size_t & k
)
```


### function neighborCells

```cpp
template <typename SourcePointType >
inline SpatialCellObserver< SourcePointType, _dim >::CellMapType neighborCells() const
```


a map of the SpatialCell(s) neighboring *this.


### function farCells

```cpp
template <typename SourcePointType >
inline SpatialCellObserver< SourcePointType, _dim >::CellMapType farCells() const
```


a map of the SpatialCell(s) neighboring *this.


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000