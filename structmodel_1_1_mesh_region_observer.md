---
title: model::MeshRegionObserver

---

# model::MeshRegionObserver



 [More...](#detailed-description)


`#include <MeshRegionObserver.h>`

Inherits from std::map< size_t, RegionType *const >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef RegionType::SimplexType | **[SimplexType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-simplextype)**  |
| typedef std::map< size_t, RegionType *const  > | **[RegionMapType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-regionmaptype)**  |
| typedef std::shared_ptr< RegionType > | **[SharedPtrType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-sharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [RegionMapType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-regionmaptype) & | **[regions](Classes/structmodel_1_1_mesh_region_observer.md#function-regions)**() const |
| [RegionMapType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-regionmaptype) & | **[regions](Classes/structmodel_1_1_mesh_region_observer.md#function-regions)**() |
| RegionType * | **[region](Classes/structmodel_1_1_mesh_region_observer.md#function-region)**(const size_t & k) |
| const RegionType * | **[region](Classes/structmodel_1_1_mesh_region_observer.md#function-region)**(const size_t & k) const |
| [SharedPtrType](Classes/structmodel_1_1_mesh_region_observer.md#typedef-sharedptrtype) | **[getSharedRegion](Classes/structmodel_1_1_mesh_region_observer.md#function-getsharedregion)**(const size_t & k) |

## Detailed Description

```cpp
template <typename RegionType >
struct model::MeshRegionObserver;
```

## Public Types Documentation

### typedef SimplexType

```cpp
typedef RegionType::SimplexType model::MeshRegionObserver< RegionType >::SimplexType;
```


### typedef RegionMapType

```cpp
typedef std::map<size_t,RegionType* const> model::MeshRegionObserver< RegionType >::RegionMapType;
```


### typedef SharedPtrType

```cpp
typedef std::shared_ptr<RegionType> model::MeshRegionObserver< RegionType >::SharedPtrType;
```


## Public Functions Documentation

### function regions

```cpp
inline const RegionMapType & regions() const
```


### function regions

```cpp
inline RegionMapType & regions()
```


### function region

```cpp
inline RegionType * region(
    const size_t & k
)
```


### function region

```cpp
inline const RegionType * region(
    const size_t & k
) const
```


### function getSharedRegion

```cpp
inline SharedPtrType getSharedRegion(
    const size_t & k
)
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000