---
title: model::SingleGlidePlaneActor

---

# model::SingleGlidePlaneActor






`#include <GlidePlaneActor.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, 2, float > | **[CompareType](Classes/structmodel_1_1_single_glide_plane_actor.md#typedef-comparetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SingleGlidePlaneActor](Classes/structmodel_1_1_single_glide_plane_actor.md#function-singleglideplaneactor)**(const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< 3 >> & glidePlane_in) |
| void | **[appendClosedPolygon](Classes/structmodel_1_1_single_glide_plane_actor.md#function-appendclosedpolygon)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, 2, 1 >> & newPoints) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| std::map< Eigen::Matrix< double, 2, 1 >, int, [CompareType](Classes/structmodel_1_1_single_glide_plane_actor.md#typedef-comparetype) > | **[uniquePointsIDs](Classes/structmodel_1_1_single_glide_plane_actor.md#variable-uniquepointsids)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, 2, 1 > > | **[points](Classes/structmodel_1_1_single_glide_plane_actor.md#variable-points)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< int, 2, 1 > > | **[segments](Classes/structmodel_1_1_single_glide_plane_actor.md#variable-segments)**  |
| const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< 3 > > & | **[glidePlane](Classes/structmodel_1_1_single_glide_plane_actor.md#variable-glideplane)**  |
| std::shared_ptr< [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) > | **[planeBase](Classes/structmodel_1_1_single_glide_plane_actor.md#variable-planebase)**  |

## Public Types Documentation

### typedef CompareType

```cpp
typedef CompareVectorsByComponent<double,2,float> model::SingleGlidePlaneActor::CompareType;
```


## Public Functions Documentation

### function SingleGlidePlaneActor

```cpp
SingleGlidePlaneActor(
    const std::shared_ptr< GlidePlane< 3 >> & glidePlane_in
)
```


### function appendClosedPolygon

```cpp
void appendClosedPolygon(
    const std::vector< Eigen::Matrix< double, 2, 1 >> & newPoints
)
```


## Public Attributes Documentation

### variable uniquePointsIDs

```cpp
std::map< Eigen::Matrix< double, 2, 1 >, int, CompareType > uniquePointsIDs;
```


### variable points

```cpp
std::vector< Eigen::Matrix< double, 2, 1 > > points;
```


### variable segments

```cpp
std::vector< Eigen::Matrix< int, 2, 1 > > segments;
```


### variable glidePlane

```cpp
const std::shared_ptr< GlidePlane< 3 > > & glidePlane;
```


### variable planeBase

```cpp
std::shared_ptr< GlidePlaneBase > planeBase;
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000