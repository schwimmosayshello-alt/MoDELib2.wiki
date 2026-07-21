---
title: model::SweepPlane

---

# model::SweepPlane



 [More...](#detailed-description)


`#include <SweepPlane.h>`

Inherits from std::map< float, std::pair< std::map< LineType::KeyType, const LineType * >, std::map< LineType::KeyType, const LineType * > > >, std::deque< std::pair< const LineType *, const LineType * > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< typename LineType::KeyType, const LineType * > | **[EventMapType](Classes/structmodel_1_1_sweep_plane.md#typedef-eventmaptype)**  |
| typedef std::map< float, std::pair< [EventMapType](Classes/structmodel_1_1_sweep_plane.md#typedef-eventmaptype), [EventMapType](Classes/structmodel_1_1_sweep_plane.md#typedef-eventmaptype) > > | **[EventContainerType](Classes/structmodel_1_1_sweep_plane.md#typedef-eventcontainertype)**  |
| typedef std::deque< std::pair< const LineType *, const LineType * > > | **[IntersectionPairContainerType](Classes/structmodel_1_1_sweep_plane.md#typedef-intersectionpaircontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [EventContainerType](Classes/structmodel_1_1_sweep_plane.md#typedef-eventcontainertype) & | **[events](Classes/structmodel_1_1_sweep_plane.md#function-events)**() const |
| [EventContainerType](Classes/structmodel_1_1_sweep_plane.md#typedef-eventcontainertype) & | **[events](Classes/structmodel_1_1_sweep_plane.md#function-events)**() |
| const [IntersectionPairContainerType](Classes/structmodel_1_1_sweep_plane.md#typedef-intersectionpaircontainertype) & | **[potentialIntersectionPairs](Classes/structmodel_1_1_sweep_plane.md#function-potentialintersectionpairs)**() const |
| const std::pair< const LineType *, const LineType * > & | **[potentialIntersectionPair](Classes/structmodel_1_1_sweep_plane.md#function-potentialintersectionpair)**(const size_t & k) const |
| void | **[addSegment](Classes/structmodel_1_1_sweep_plane.md#function-addsegment)**(const double & xStart, const double & xEnd, const LineType & line) |
| void | **[computeIntersectionPairs](Classes/structmodel_1_1_sweep_plane.md#function-computeintersectionpairs)**() |

## Detailed Description

```cpp
template <typename LineType ,
int dim>
struct model::SweepPlane;
```


[https://en.wikipedia.org/wiki/Bentley–Ottmann_algorithm](https://en.wikipedia.org/wiki/Bentley–Ottmann_algorithm)

## Public Types Documentation

### typedef EventMapType

```cpp
typedef std::map<typename LineType::KeyType,const LineType*> model::SweepPlane< LineType, dim >::EventMapType;
```


### typedef EventContainerType

```cpp
typedef std::map<float,std::pair<EventMapType,EventMapType> > model::SweepPlane< LineType, dim >::EventContainerType;
```


### typedef IntersectionPairContainerType

```cpp
typedef std::deque<std::pair<const LineType*,const LineType*> > model::SweepPlane< LineType, dim >::IntersectionPairContainerType;
```


## Public Functions Documentation

### function events

```cpp
inline const EventContainerType & events() const
```


### function events

```cpp
inline EventContainerType & events()
```


### function potentialIntersectionPairs

```cpp
inline const IntersectionPairContainerType & potentialIntersectionPairs() const
```


### function potentialIntersectionPair

```cpp
inline const std::pair< const LineType *, const LineType * > & potentialIntersectionPair(
    const size_t & k
) const
```


### function addSegment

```cpp
inline void addSegment(
    const double & xStart,
    const double & xEnd,
    const LineType & line
)
```


### function computeIntersectionPairs

```cpp
inline void computeIntersectionPairs()
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000