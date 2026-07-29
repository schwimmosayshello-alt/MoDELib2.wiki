---

![Diagram](images/structmodel_1_1_segment_segment_distance__coll__graph.jpg)
title: model::SegmentSegmentDistance

---

# model::SegmentSegmentDistance



 [More...](#detailed-description)


`#include <SegmentSegmentDistance.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_segment_segment_distance#typedef-vectordim)**  |
| typedef Eigen::Matrix< long double, dim, 1 > | **[VectorDimLD](structmodel_1_1_segment_segment_distance#typedef-vectordimld)**  |
| typedef std::tuple< [VectorDim](structmodel_1_1_segment_segment_distance#typedef-vectordim), double, double > | **[IntersectionPointType](structmodel_1_1_segment_segment_distance#typedef-intersectionpointtype)**  |
| typedef std::deque< [IntersectionPointType](structmodel_1_1_segment_segment_distance#typedef-intersectionpointtype) > | **[IntersectionContainerType](structmodel_1_1_segment_segment_distance#typedef-intersectioncontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| long double | **[limitRange](structmodel_1_1_segment_segment_distance#function-limitrange)**(const long double & v) |
| std::pair< long double, long double > | **[step4U](structmodel_1_1_segment_segment_distance#function-step4u)**(const long double & T) const |
| std::pair< long double, long double > | **[step4](structmodel_1_1_segment_segment_distance#function-step4)**(const long double & U) const |
| std::pair< long double, long double > | **[step3](structmodel_1_1_segment_segment_distance#function-step3)**(const long double & T) const |
| std::pair< long double, long double > | **[step2](structmodel_1_1_segment_segment_distance#function-step2)**() const |
| std::pair< long double, long double > | **[getTU](structmodel_1_1_segment_segment_distance#function-gettu)**() const |
| | **[SegmentSegmentDistance](structmodel_1_1_segment_segment_distance#function-segmentsegmentdistance)**(const [VectorDim](structmodel_1_1_segment_segment_distance#typedef-vectordim) & A0, const [VectorDim](structmodel_1_1_segment_segment_distance#typedef-vectordim) & B0, const [VectorDim](structmodel_1_1_segment_segment_distance#typedef-vectordim) & C0, const [VectorDim](structmodel_1_1_segment_segment_distance#typedef-vectordim) & D0, const double & degeneracyValue_in =0.0) |
| [IntersectionContainerType](structmodel_1_1_segment_segment_distance#typedef-intersectioncontainertype) | **[intersectionSegment](structmodel_1_1_segment_segment_distance#function-intersectionsegment)**() const |
| bool | **[isIntersecting](structmodel_1_1_segment_segment_distance#function-isintersecting)**(const double tolerance =FLT_EPSILON) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[tol](structmodel_1_1_segment_segment_distance#variable-tol)**  |
| const [VectorDimLD](structmodel_1_1_segment_segment_distance#typedef-vectordimld) | **[A](structmodel_1_1_segment_segment_distance#variable-a)**  |
| const [VectorDimLD](structmodel_1_1_segment_segment_distance#typedef-vectordimld) | **[B](structmodel_1_1_segment_segment_distance#variable-b)**  |
| const [VectorDimLD](structmodel_1_1_segment_segment_distance#typedef-vectordimld) | **[C](structmodel_1_1_segment_segment_distance#variable-c)**  |
| const [VectorDimLD](structmodel_1_1_segment_segment_distance#typedef-vectordimld) | **[D](structmodel_1_1_segment_segment_distance#variable-d)**  |
| const double | **[degeneracyValue](structmodel_1_1_segment_segment_distance#variable-degeneracyvalue)**  |
| const [VectorDimLD](structmodel_1_1_segment_segment_distance#typedef-vectordimld) | **[d1](structmodel_1_1_segment_segment_distance#variable-d1)**  |
| const [VectorDimLD](structmodel_1_1_segment_segment_distance#typedef-vectordimld) | **[d2](structmodel_1_1_segment_segment_distance#variable-d2)**  |
| const [VectorDimLD](structmodel_1_1_segment_segment_distance#typedef-vectordimld) | **[d12](structmodel_1_1_segment_segment_distance#variable-d12)**  |
| const long double | **[R](structmodel_1_1_segment_segment_distance#variable-r)**  |
| const long double | **[S1](structmodel_1_1_segment_segment_distance#variable-s1)**  |
| const long double | **[S2](structmodel_1_1_segment_segment_distance#variable-s2)**  |
| const long double | **[D1](structmodel_1_1_segment_segment_distance#variable-d1)**  |
| const long double | **[D2](structmodel_1_1_segment_segment_distance#variable-d2)**  |
| const long double | **[den](structmodel_1_1_segment_segment_distance#variable-den)**  |
| const std::pair< long double, long double > | **[tu](structmodel_1_1_segment_segment_distance#variable-tu)**  |
| const long double | **[t](structmodel_1_1_segment_segment_distance#variable-t)**  |
| const long double | **[u](structmodel_1_1_segment_segment_distance#variable-u)**  |
| const long double | **[dMin](structmodel_1_1_segment_segment_distance#variable-dmin)**  |
| const [VectorDim](structmodel_1_1_segment_segment_distance#typedef-vectordim) | **[x0](structmodel_1_1_segment_segment_distance#variable-x0)**  |
| const [VectorDim](structmodel_1_1_segment_segment_distance#typedef-vectordim) | **[x1](structmodel_1_1_segment_segment_distance#variable-x1)**  |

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


[A](class_a)start point of first segment 

[B](class_b)end point of first segment 

[C](class_c)start point of second segment 

[D](class_d)end point of second segment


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

Updated on 2026-07-29 at 15:47:13 +0000
