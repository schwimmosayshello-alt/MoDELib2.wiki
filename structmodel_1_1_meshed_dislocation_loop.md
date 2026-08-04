---

![Diagram](images/structmodel_1_1_meshed_dislocation_loop__coll__graph.jpg)
title: model::MeshedDislocationLoop

---

# model::MeshedDislocationLoop






`#include <MeshedDislocationLoop.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_meshed_dislocation_loop#typedef-matrixdim)**  |
| typedef [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, 2, float > | **[CompareType](structmodel_1_1_meshed_dislocation_loop#typedef-comparetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MeshedDislocationLoop](structmodel_1_1_meshed_dislocation_loop#function-mesheddislocationloop)**(const [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) & burgers_in, const [GlidePlane](structmodel_1_1_glide_plane)< 3 > & plane, const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, 3, 1 >> & globalBndPts, const [DislocationNetwork](classmodel_1_1_dislocation_network)< 3 > & DN, const double & meshSize, const double & localMeshSize) |
| void | **[update](structmodel_1_1_meshed_dislocation_loop#function-update)**() |
| [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) | **[plasticDisplacementKernel](structmodel_1_1_meshed_dislocation_loop#function-plasticdisplacementkernel)**(const Eigen::Ref< const [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) > & x) const |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[plasticDisplacement](structmodel_1_1_meshed_dislocation_loop#function-plasticdisplacement)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, 3 >> points) const |
| [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) | **[triangleAreaVector](structmodel_1_1_meshed_dislocation_loop#function-triangleareavector)**(const Eigen::Vector3i & tri) const |
| double | **[solidAngle](structmodel_1_1_meshed_dislocation_loop#function-solidangle)**(const [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) & x, const size_t & triID) const |
| template <typename T \> <br>int | **[sgn](structmodel_1_1_meshed_dislocation_loop#function-sgn)**(const T & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| std::map< Eigen::Matrix< double, 2, 1 >, int, [CompareType](structmodel_1_1_meshed_dislocation_loop#typedef-comparetype) > | **[uniquePointsIDs](structmodel_1_1_meshed_dislocation_loop#variable-uniquepointsids)**  |
| [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) | **[burgers](structmodel_1_1_meshed_dislocation_loop#variable-burgers)**  |
| [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) > | **[periodicShifts](structmodel_1_1_meshed_dislocation_loop#variable-periodicshifts)**  |
| std::deque< [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) > | **[points](structmodel_1_1_meshed_dislocation_loop#variable-points)**  |
| std::deque< [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) > | **[heightPoints](structmodel_1_1_meshed_dislocation_loop#variable-heightpoints)**  |
| std::deque< [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) > | **[displacements](structmodel_1_1_meshed_dislocation_loop#variable-displacements)**  |
| std::deque< [VectorDim](structmodel_1_1_meshed_dislocation_loop#typedef-vectordim) > | **[heightDisplacements](structmodel_1_1_meshed_dislocation_loop#variable-heightdisplacements)**  |
| std::deque< [MatrixDim](structmodel_1_1_meshed_dislocation_loop#typedef-matrixdim) > | **[invVertexMatrix](structmodel_1_1_meshed_dislocation_loop#variable-invvertexmatrix)**  |
| std::deque< [MatrixDim](structmodel_1_1_meshed_dislocation_loop#typedef-matrixdim) > | **[defGradients](structmodel_1_1_meshed_dislocation_loop#variable-defgradients)**  |
| std::deque< Eigen::Vector3i > | **[triangles](structmodel_1_1_meshed_dislocation_loop#variable-triangles)**  |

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

Updated on 2026-08-04 at 20:08:52 +0000
