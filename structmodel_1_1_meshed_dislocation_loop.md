---
title: model::MeshedDislocationLoop

---

# model::MeshedDislocationLoop






`#include <MeshedDislocationLoop.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-matrixdim)**  |
| typedef [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, 2, float > | **[CompareType](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-comparetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MeshedDislocationLoop](Classes/structmodel_1_1_meshed_dislocation_loop.md#function-mesheddislocationloop)**(const [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) & burgers_in, const [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< 3 > & plane, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, 3, 1 >> & globalBndPts, const [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< 3 > & DN, const double & meshSize, const double & localMeshSize) |
| void | **[update](Classes/structmodel_1_1_meshed_dislocation_loop.md#function-update)**() |
| [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) | **[plasticDisplacementKernel](Classes/structmodel_1_1_meshed_dislocation_loop.md#function-plasticdisplacementkernel)**(const Eigen::Ref< const [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) > & x) const |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[plasticDisplacement](Classes/structmodel_1_1_meshed_dislocation_loop.md#function-plasticdisplacement)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, 3 >> points) const |
| [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) | **[triangleAreaVector](Classes/structmodel_1_1_meshed_dislocation_loop.md#function-triangleareavector)**(const Eigen::Vector3i & tri) const |
| double | **[solidAngle](Classes/structmodel_1_1_meshed_dislocation_loop.md#function-solidangle)**(const [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) & x, const size_t & triID) const |
| template <typename T \> <br>int | **[sgn](Classes/structmodel_1_1_meshed_dislocation_loop.md#function-sgn)**(const T & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| std::map< Eigen::Matrix< double, 2, 1 >, int, [CompareType](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-comparetype) > | **[uniquePointsIDs](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-uniquepointsids)**  |
| [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) | **[burgers](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-burgers)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) > | **[periodicShifts](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-periodicshifts)**  |
| std::deque< [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) > | **[points](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-points)**  |
| std::deque< [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) > | **[heightPoints](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-heightpoints)**  |
| std::deque< [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) > | **[displacements](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-displacements)**  |
| std::deque< [VectorDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-vectordim) > | **[heightDisplacements](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-heightdisplacements)**  |
| std::deque< [MatrixDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-matrixdim) > | **[invVertexMatrix](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-invvertexmatrix)**  |
| std::deque< [MatrixDim](Classes/structmodel_1_1_meshed_dislocation_loop.md#typedef-matrixdim) > | **[defGradients](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-defgradients)**  |
| std::deque< Eigen::Vector3i > | **[triangles](Classes/structmodel_1_1_meshed_dislocation_loop.md#variable-triangles)**  |

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::MeshedDislocationLoop::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,3,3> model::MeshedDislocationLoop::MatrixDim;
```


### typedef CompareType

```cpp
typedef CompareVectorsByComponent<double,2,float> model::MeshedDislocationLoop::CompareType;
```


## Public Functions Documentation

### function MeshedDislocationLoop

```cpp
MeshedDislocationLoop(
    const VectorDim & burgers_in,
    const GlidePlane< 3 > & plane,
    const std::vector< Eigen::Matrix< double, 3, 1 >> & globalBndPts,
    const DislocationNetwork< 3 > & DN,
    const double & meshSize,
    const double & localMeshSize
)
```


### function update

```cpp
void update()
```


### function plasticDisplacementKernel

```cpp
VectorDim plasticDisplacementKernel(
    const Eigen::Ref< const VectorDim > & x
) const
```


### function plasticDisplacement

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > plasticDisplacement(
    Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, 3 >> points
) const
```


### function triangleAreaVector

```cpp
VectorDim triangleAreaVector(
    const Eigen::Vector3i & tri
) const
```


### function solidAngle

```cpp
double solidAngle(
    const VectorDim & x,
    const size_t & triID
) const
```


### function sgn

```cpp
template <typename T >
static inline int sgn(
    const T & val
)
```


## Public Attributes Documentation

### variable uniquePointsIDs

```cpp
std::map< Eigen::Matrix< double, 2, 1 >, int, CompareType > uniquePointsIDs;
```


### variable burgers

```cpp
VectorDim burgers;
```


### variable periodicShifts

```cpp
std::vector< VectorDim > periodicShifts;
```


### variable points

```cpp
std::deque< VectorDim > points;
```


### variable heightPoints

```cpp
std::deque< VectorDim > heightPoints;
```


### variable displacements

```cpp
std::deque< VectorDim > displacements;
```


### variable heightDisplacements

```cpp
std::deque< VectorDim > heightDisplacements;
```


### variable invVertexMatrix

```cpp
std::deque< MatrixDim > invVertexMatrix;
```


### variable defGradients

```cpp
std::deque< MatrixDim > defGradients;
```


### variable triangles

```cpp
std::deque< Eigen::Vector3i > triangles;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000