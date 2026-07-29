---

![Diagram](images/structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4__coll__graph.jpg)
title: model::FieldPoint< Derived, _dim >

---

# model::FieldPoint< Derived, _dim >



 [More...](#detailed-description)


`#include <FieldPoint.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef SpatialCellObserver< Derived, _dim > | **[SpatialCellObserverType](structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4#typedef-spatialcellobservertype)**  |
| typedef SpatialCellObserverType::VectorDimD | **[VectorDimD](structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4#typedef-vectordimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const size_t & | **[mpiID](structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4#function-mpiid)**() const |
| void | **[set_mpiID](structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4#function-set-mpiid)**(const size_t & k) |
| template <typename SourcePointType \> <br>SpatialCellObserver< SourcePointType, _dim >::CellMapType | **[neighborCells](structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4#function-neighborcells)**() const |
| template <typename SourcePointType \> <br>SpatialCellObserver< SourcePointType, _dim >::CellMapType | **[farCells](structmodel_1_1_field_point_3_01_derived_00_01__dim_01_4#function-farcells)**() const |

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

Updated on 2026-07-29 at 15:38:56 +0000
