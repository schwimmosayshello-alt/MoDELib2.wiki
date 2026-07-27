---
title: model::SegmentSegmentDistance

---

# model::SegmentSegmentDistance



 [More...](#detailed-description)


`#include <SegmentSegmentDistance.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< long double, dim, 1 > | **[VectorDimLD](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordimld)**  |
| typedef std::tuple< [VectorDim](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordim), double, double > | **[IntersectionPointType](Classes/structmodel_1_1_segment_segment_distance.md#typedef-intersectionpointtype)**  |
| typedef std::deque< [IntersectionPointType](Classes/structmodel_1_1_segment_segment_distance.md#typedef-intersectionpointtype) > | **[IntersectionContainerType](Classes/structmodel_1_1_segment_segment_distance.md#typedef-intersectioncontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| long double | **[limitRange](Classes/structmodel_1_1_segment_segment_distance.md#function-limitrange)**(const long double & v) |
| std::pair< long double, long double > | **[step4U](Classes/structmodel_1_1_segment_segment_distance.md#function-step4u)**(const long double & T) const |
| std::pair< long double, long double > | **[step4](Classes/structmodel_1_1_segment_segment_distance.md#function-step4)**(const long double & U) const |
| std::pair< long double, long double > | **[step3](Classes/structmodel_1_1_segment_segment_distance.md#function-step3)**(const long double & T) const |
| std::pair< long double, long double > | **[step2](Classes/structmodel_1_1_segment_segment_distance.md#function-step2)**() const |
| std::pair< long double, long double > | **[getTU](Classes/structmodel_1_1_segment_segment_distance.md#function-gettu)**() const |
| | **[SegmentSegmentDistance](Classes/structmodel_1_1_segment_segment_distance.md#function-segmentsegmentdistance)**(const [VectorDim](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordim) & A0, const [VectorDim](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordim) & B0, const [VectorDim](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordim) & C0, const [VectorDim](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordim) & D0, const double & degeneracyValue_in =0.0) |
| [IntersectionContainerType](Classes/structmodel_1_1_segment_segment_distance.md#typedef-intersectioncontainertype) | **[intersectionSegment](Classes/structmodel_1_1_segment_segment_distance.md#function-intersectionsegment)**() const |
| bool | **[isIntersecting](Classes/structmodel_1_1_segment_segment_distance.md#function-isintersecting)**(const double tolerance =FLT_EPSILON) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[tol](Classes/structmodel_1_1_segment_segment_distance.md#variable-tol)**  |
| const [VectorDimLD](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordimld) | **[A](Classes/structmodel_1_1_segment_segment_distance.md#variable-a)**  |
| const [VectorDimLD](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordimld) | **[B](Classes/structmodel_1_1_segment_segment_distance.md#variable-b)**  |
| const [VectorDimLD](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordimld) | **[C](Classes/structmodel_1_1_segment_segment_distance.md#variable-c)**  |
| const [VectorDimLD](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordimld) | **[D](Classes/structmodel_1_1_segment_segment_distance.md#variable-d)**  |
| const double | **[degeneracyValue](Classes/structmodel_1_1_segment_segment_distance.md#variable-degeneracyvalue)**  |
| const [VectorDimLD](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordimld) | **[d1](Classes/structmodel_1_1_segment_segment_distance.md#variable-d1)**  |
| const [VectorDimLD](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordimld) | **[d2](Classes/structmodel_1_1_segment_segment_distance.md#variable-d2)**  |
| const [VectorDimLD](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordimld) | **[d12](Classes/structmodel_1_1_segment_segment_distance.md#variable-d12)**  |
| const long double | **[R](Classes/structmodel_1_1_segment_segment_distance.md#variable-r)**  |
| const long double | **[S1](Classes/structmodel_1_1_segment_segment_distance.md#variable-s1)**  |
| const long double | **[S2](Classes/structmodel_1_1_segment_segment_distance.md#variable-s2)**  |
| const long double | **[D1](Classes/structmodel_1_1_segment_segment_distance.md#variable-d1)**  |
| const long double | **[D2](Classes/structmodel_1_1_segment_segment_distance.md#variable-d2)**  |
| const long double | **[den](Classes/structmodel_1_1_segment_segment_distance.md#variable-den)**  |
| const std::pair< long double, long double > | **[tu](Classes/structmodel_1_1_segment_segment_distance.md#variable-tu)**  |
| const long double | **[t](Classes/structmodel_1_1_segment_segment_distance.md#variable-t)**  |
| const long double | **[u](Classes/structmodel_1_1_segment_segment_distance.md#variable-u)**  |
| const long double | **[dMin](Classes/structmodel_1_1_segment_segment_distance.md#variable-dmin)**  |
| const [VectorDim](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordim) | **[x0](Classes/structmodel_1_1_segment_segment_distance.md#variable-x0)**  |
| const [VectorDim](Classes/structmodel_1_1_segment_segment_distance.md#typedef-vectordim) | **[x1](Classes/structmodel_1_1_segment_segment_distance.md#variable-x1)**  |

## Detailed Description

```cpp
template <int dim>
struct model::SegmentSegmentDistance;
```


Class template which computes the distance between two lines segments in dimension dim. Algorithm adapted from V. LUMELSKY. ON FAST COMPUTATION OF DISTANCE BETWEEN LINE SEGMENTS. Information Processing Letters 21 (1985) 55-61. 

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::SegmentSegmentDistance< dim >::VectorDim;
```


### typedef VectorDimLD

```cpp
typedef Eigen::Matrix<long double,dim,1> model::SegmentSegmentDistance< dim >::VectorDimLD;
```


### typedef IntersectionPointType

```cpp
typedef std::tuple<VectorDim,double,double> model::SegmentSegmentDistance< dim >::IntersectionPointType;
```


### typedef IntersectionContainerType

```cpp
typedef std::deque<IntersectionPointType> model::SegmentSegmentDistance< dim >::IntersectionContainerType;
```


## Public Functions Documentation

### function limitRange

```cpp
static long double limitRange(
    const long double & v
)
```


### function step4U

```cpp
std::pair< long double, long double > step4U(
    const long double & T
) const
```


Compute t from eq. (10) and limit by eq. (12)


### function step4

```cpp
std::pair< long double, long double > step4(
    const long double & U
) const
```


Compute t from eq. (10) and limit by eq. (12)


### function step3

```cpp
std::pair< long double, long double > step3(
    const long double & T
) const
```


### function step2

```cpp
std::pair< long double, long double > step2() const
```


### function getTU

```cpp
std::pair< long double, long double > getTU() const
```


### function SegmentSegmentDistance

```cpp
SegmentSegmentDistance(
    const VectorDim & A0,
    const VectorDim & B0,
    const VectorDim & C0,
    const VectorDim & D0,
    const double & degeneracyValue_in =0.0
)
```


[A](Classes/class_a.md)start point of first segment 

[B](Classes/class_b.md)end point of first segment 

[C](Classes/class_c.md)start point of second segment 

[D](Classes/class_d.md)end point of second segment


### function intersectionSegment

```cpp
IntersectionContainerType intersectionSegment() const
```


### function isIntersecting

```cpp
bool isIntersecting(
    const double tolerance =FLT_EPSILON
) const
```


## Public Attributes Documentation

### variable tol

```cpp
static constexpr double tol =100*DBL_EPSILON;
```


### variable A

```cpp
const VectorDimLD A;
```


### variable B

```cpp
const VectorDimLD B;
```


### variable C

```cpp
const VectorDimLD C;
```


### variable D

```cpp
const VectorDimLD D;
```


### variable degeneracyValue

```cpp
const double degeneracyValue;
```


### variable d1

```cpp
const VectorDimLD d1;
```


### variable d2

```cpp
const VectorDimLD d2;
```


### variable d12

```cpp
const VectorDimLD d12;
```


### variable R

```cpp
const long double R;
```


### variable S1

```cpp
const long double S1;
```


### variable S2

```cpp
const long double S2;
```


### variable D1

```cpp
const long double D1;
```


### variable D2

```cpp
const long double D2;
```


### variable den

```cpp
const long double den;
```


### variable tu

```cpp
const std::pair< long double, long double > tu;
```


### variable t

```cpp
const long double t;
```


### variable u

```cpp
const long double u;
```


### variable dMin

```cpp
const long double dMin;
```


### variable x0

```cpp
const VectorDim x0;
```


### variable x1

```cpp
const VectorDim x1;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000