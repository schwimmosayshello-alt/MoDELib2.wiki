---

![Diagram](images/structmodel_1_1_single_glide_plane_actor__coll__graph.jpg)
title: model::SingleGlidePlaneActor

---

# model::SingleGlidePlaneActor






`#include <GlidePlaneActor.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, 2, float > | **[CompareType](structmodel_1_1_single_glide_plane_actor#typedef-comparetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SingleGlidePlaneActor](structmodel_1_1_single_glide_plane_actor#function-singleglideplaneactor)**(const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< 3 >> & glidePlane_in) |
| void | **[appendClosedPolygon](structmodel_1_1_single_glide_plane_actor#function-appendclosedpolygon)**(const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, 2, 1 >> & newPoints) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| std::map< Eigen::Matrix< double, 2, 1 >, int, [CompareType](structmodel_1_1_single_glide_plane_actor#typedef-comparetype) > | **[uniquePointsIDs](structmodel_1_1_single_glide_plane_actor#variable-uniquepointsids)**  |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, 2, 1 > > | **[points](structmodel_1_1_single_glide_plane_actor#variable-points)**  |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< int, 2, 1 > > | **[segments](structmodel_1_1_single_glide_plane_actor#variable-segments)**  |
| const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< 3 > > & | **[glidePlane](structmodel_1_1_single_glide_plane_actor#variable-glideplane)**  |
| std::shared_ptr< [GlidePlaneBase](structmodel_1_1_glide_plane_base) > | **[planeBase](structmodel_1_1_single_glide_plane_actor#variable-planebase)**  |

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

Updated on 2026-07-29 at 15:47:13 +0000
