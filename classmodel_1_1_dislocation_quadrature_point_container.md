---
title: model::DislocationQuadraturePointContainer

---

# model::DislocationQuadraturePointContainer



 [More...](#detailed-description)


`#include <DislocationQuadraturePoint.h>`

Inherits from std::deque< DislocationQuadraturePoint< dim > >

Inherited by [model::DislocationSegment< dim >](Classes/classmodel_1_1_dislocation_segment.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[update](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-update)**(const [LinkType](Classes/classmodel_1_1_dislocation_segment.md) & parentSegment, const bool & isClimbStep) |
| void | **[create](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-create)**(const [LinkType](Classes/classmodel_1_1_dislocation_segment.md) & parentSegment, const double & quadPerLength, const bool & isClimbStep) |
| const [DislocationQuadraturePointContainerType](Classes/classmodel_1_1_dislocation_quadrature_point_container.md) & | **[quadraturePoints](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-quadraturepoints)**() const |
| [DislocationQuadraturePointContainerType](Classes/classmodel_1_1_dislocation_quadrature_point_container.md) & | **[quadraturePoints](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-quadraturepoints)**() |
| const [DislocationQuadraturePointType](Classes/structmodel_1_1_dislocation_quadrature_point.md) & | **[quadraturePoint](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-quadraturepoint)**(const int & k) const |
| VectorNdof | **[nodalVelocityVector](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-nodalvelocityvector)**(const [LinkType](Classes/classmodel_1_1_dislocation_segment.md) & parentSegment) const |
| MatrixNdof | **[nodalVelocityMatrix](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-nodalvelocitymatrix)**(const [LinkType](Classes/classmodel_1_1_dislocation_segment.md) & parentSegment) const |
| VectorDim | **[glideVelocityIntegral](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-glidevelocityintegral)**() const |
| VectorDim | **[pkIntegral](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-pkintegral)**() const |
| MatrixDim | **[stressIntegral](Classes/classmodel_1_1_dislocation_quadrature_point_container.md#function-stressintegral)**() const |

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

Updated on 2026-07-19 at 19:11:57 +0000