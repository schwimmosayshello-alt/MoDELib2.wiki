---

![Diagram](images/structmodel_1_1_sweep_plane__inherit__graph.jpg)
title: model::SweepPlane

---

# model::SweepPlane



 [More...](#detailed-description)


`#include <SweepPlane.h>`

Inherits from std::map< float, std::pair< std::map< LineType::KeyType, const LineType * >, std::map< LineType::KeyType, const LineType * > > >, std::deque< std::pair< const LineType *, const LineType * > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< typename LineType::KeyType, const LineType * > | **[EventMapType](structmodel_1_1_sweep_plane#typedef-eventmaptype)**  |
| typedef std::map< float, std::pair< [EventMapType](structmodel_1_1_sweep_plane#typedef-eventmaptype), [EventMapType](structmodel_1_1_sweep_plane#typedef-eventmaptype) > > | **[EventContainerType](structmodel_1_1_sweep_plane#typedef-eventcontainertype)**  |
| typedef std::deque< std::pair< const LineType *, const LineType * > > | **[IntersectionPairContainerType](structmodel_1_1_sweep_plane#typedef-intersectionpaircontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [EventContainerType](structmodel_1_1_sweep_plane#typedef-eventcontainertype) & | **[events](structmodel_1_1_sweep_plane#function-events)**() const |
| [EventContainerType](structmodel_1_1_sweep_plane#typedef-eventcontainertype) & | **[events](structmodel_1_1_sweep_plane#function-events)**() |
| const [IntersectionPairContainerType](structmodel_1_1_sweep_plane#typedef-intersectionpaircontainertype) & | **[potentialIntersectionPairs](structmodel_1_1_sweep_plane#function-potentialintersectionpairs)**() const |
| const std::pair< const LineType *, const LineType * > & | **[potentialIntersectionPair](structmodel_1_1_sweep_plane#function-potentialintersectionpair)**(const size_t & k) const |
| void | **[addSegment](structmodel_1_1_sweep_plane#function-addsegment)**(const double & xStart, const double & xEnd, const LineType & line) |
| void | **[computeIntersectionPairs](structmodel_1_1_sweep_plane#function-computeintersectionpairs)**() |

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

Updated on 2026-08-04 at 20:05:20 +0000
