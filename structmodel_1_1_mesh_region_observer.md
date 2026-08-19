---

![Diagram](images/structmodel_1_1_mesh_region_observer__inherit__graph.jpg)
title: model::MeshRegionObserver

---

# model::MeshRegionObserver



 [More...](#detailed-description)


`#include <MeshRegionObserver.h>`

Inherits from std::map< size_t, RegionType *const >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef RegionType::SimplexType | **[SimplexType](structmodel_1_1_mesh_region_observer#typedef-simplextype)**  |
| typedef std::map< size_t, RegionType *const  > | **[RegionMapType](structmodel_1_1_mesh_region_observer#typedef-regionmaptype)**  |
| typedef std::shared_ptr< RegionType > | **[SharedPtrType](structmodel_1_1_mesh_region_observer#typedef-sharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [RegionMapType](structmodel_1_1_mesh_region_observer#typedef-regionmaptype) & | **[regions](structmodel_1_1_mesh_region_observer#function-regions)**() const |
| [RegionMapType](structmodel_1_1_mesh_region_observer#typedef-regionmaptype) & | **[regions](structmodel_1_1_mesh_region_observer#function-regions)**() |
| RegionType * | **[region](structmodel_1_1_mesh_region_observer#function-region)**(const size_t & k) |
| const RegionType * | **[region](structmodel_1_1_mesh_region_observer#function-region)**(const size_t & k) const |
| [SharedPtrType](structmodel_1_1_mesh_region_observer#typedef-sharedptrtype) | **[getSharedRegion](structmodel_1_1_mesh_region_observer#function-getsharedregion)**(const size_t & k) |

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

Updated on 2026-08-19 at 15:33:35 +0000
