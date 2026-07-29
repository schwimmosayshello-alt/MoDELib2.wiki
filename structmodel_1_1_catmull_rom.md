---

![Diagram](images/structmodel_1_1_catmull_rom__coll__graph.jpg)
title: model::CatmullRom

---

# model::CatmullRom






`#include <CatmullRom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename T \> <br>Eigen::Matrix< double, T::dim, 1 > | **[loopTangent](structmodel_1_1_catmull_rom#function-looptangent)**(const std::set< [LoopLink](classmodel_1_1_loop_link)< T > * > & segmentSet) |
| template <typename T \> <br>std::map< size_t, std::pair< double, Eigen::Matrix< double, T::dim, 1 > > > | **[loopTangentCoeffs](structmodel_1_1_catmull_rom#function-looptangentcoeffs)**(const std::set< [LoopLink](classmodel_1_1_loop_link)< T > * > & segmentSet) |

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

Updated on 2026-07-29 at 15:38:56 +0000
