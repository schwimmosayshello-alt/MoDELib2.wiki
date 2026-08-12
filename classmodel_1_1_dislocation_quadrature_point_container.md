---

![Diagram](images/classmodel_1_1_dislocation_quadrature_point_container__inherit__graph.jpg)
title: model::DislocationQuadraturePointContainer

---

# model::DislocationQuadraturePointContainer



 [More...](#detailed-description)


`#include <DislocationQuadraturePoint.h>`

Inherits from std::deque< DislocationQuadraturePoint< dim > >

Inherited by [model::DislocationSegment< dim >](classmodel_1_1_dislocation_segment)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[update](classmodel_1_1_dislocation_quadrature_point_container#function-update)**(const [LinkType](classmodel_1_1_dislocation_segment) & parentSegment, const bool & isClimbStep) |
| void | **[create](classmodel_1_1_dislocation_quadrature_point_container#function-create)**(const [LinkType](classmodel_1_1_dislocation_segment) & parentSegment, const double & quadPerLength, const bool & isClimbStep) |
| const [DislocationQuadraturePointContainerType](classmodel_1_1_dislocation_quadrature_point_container) & | **[quadraturePoints](classmodel_1_1_dislocation_quadrature_point_container#function-quadraturepoints)**() const |
| [DislocationQuadraturePointContainerType](classmodel_1_1_dislocation_quadrature_point_container) & | **[quadraturePoints](classmodel_1_1_dislocation_quadrature_point_container#function-quadraturepoints)**() |
| const [DislocationQuadraturePointType](structmodel_1_1_dislocation_quadrature_point) & | **[quadraturePoint](classmodel_1_1_dislocation_quadrature_point_container#function-quadraturepoint)**(const int & k) const |
| VectorNdof | **[nodalVelocityVector](classmodel_1_1_dislocation_quadrature_point_container#function-nodalvelocityvector)**(const [LinkType](classmodel_1_1_dislocation_segment) & parentSegment) const |
| MatrixNdof | **[nodalVelocityMatrix](classmodel_1_1_dislocation_quadrature_point_container#function-nodalvelocitymatrix)**(const [LinkType](classmodel_1_1_dislocation_segment) & parentSegment) const |
| VectorDim | **[glideVelocityIntegral](classmodel_1_1_dislocation_quadrature_point_container#function-glidevelocityintegral)**() const |
| VectorDim | **[pkIntegral](classmodel_1_1_dislocation_quadrature_point_container#function-pkintegral)**() const |
| MatrixDim | **[stressIntegral](classmodel_1_1_dislocation_quadrature_point_container#function-stressintegral)**() const |

## Detailed Description

```cpp
template <int dim>
class model::DislocationQuadraturePointContainer;
```

## Public Functions Documentation

### function update

```cpp
void update(
    const LinkType & parentSegment,
    const bool & isClimbStep
)
```


### function create

```cpp
void create(
    const LinkType & parentSegment,
    const double & quadPerLength,
    const bool & isClimbStep
)
```


### function quadraturePoints

```cpp
const DislocationQuadraturePointContainerType & quadraturePoints() const
```


### function quadraturePoints

```cpp
DislocationQuadraturePointContainerType & quadraturePoints()
```


### function quadraturePoint

```cpp
const DislocationQuadraturePointType & quadraturePoint(
    const int & k
) const
```


### function nodalVelocityVector

```cpp
VectorNdof nodalVelocityVector(
    const LinkType & parentSegment
) const
```


### function nodalVelocityMatrix

```cpp
MatrixNdof nodalVelocityMatrix(
    const LinkType & parentSegment
) const
```


### function glideVelocityIntegral

```cpp
VectorDim glideVelocityIntegral() const
```


The integral of the glide velocity over the segment.


### function pkIntegral

```cpp
VectorDim pkIntegral() const
```


The integral of the PK force over the segment.


### function stressIntegral

```cpp
MatrixDim stressIntegral() const
```


The integral of the stress over the segment.


-------------------------------

Updated on 2026-08-12 at 16:27:00 +0000
