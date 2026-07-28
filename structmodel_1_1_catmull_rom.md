---
title: model::CatmullRom

---

# model::CatmullRom






`#include <CatmullRom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< double, T::dim, 1 > | **[loopTangent](Classes/structmodel_1_1_catmull_rom.md#function-looptangent)**(const std::set< [LoopLink](Classes/classmodel_1_1_loop_link.md)< T > * > & segmentSet) |
| template <typename T \> <br>std::map< size_t, std::pair< double, Eigen::Matrix< double, T::dim, 1 > > > | **[loopTangentCoeffs](Classes/structmodel_1_1_catmull_rom.md#function-looptangentcoeffs)**(const std::set< [LoopLink](Classes/classmodel_1_1_loop_link.md)< T > * > & segmentSet) |

## Public Functions Documentation

### function loopTangent

```cpp
template <typename T >
static inline Eigen::Matrix< double, T::dim, 1 > loopTangent(
    const std::set< LoopLink< T > * > & segmentSet
)
```


### function loopTangentCoeffs

```cpp
template <typename T >
static inline std::map< size_t, std::pair< double, Eigen::Matrix< double, T::dim, 1 > > > loopTangentCoeffs(
    const std::set< LoopLink< T > * > & segmentSet
)
```


a map<snID,pair>, where snID is the NetworkComponent ID of a node, pair.second is the position of a neighbor node, and pair.first is the scalar coefficient which multiplies the position of the neighbor node in the calculation of the loop tangent at the node snID.


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000