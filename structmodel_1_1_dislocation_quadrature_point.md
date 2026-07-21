---
title: model::DislocationQuadraturePoint

---

# model::DislocationQuadraturePoint



 [More...](#detailed-description)


`#include <DislocationQuadraturePoint.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< float, dim, dim > | **[MatrixDimF](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixdimf)**  |
| typedef Eigen::Matrix< double, dim, [Ndof](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-ndof) > | **[MatrixDimNdof](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixdimndof)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-ncoeff), [Ncoeff](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-ncoeff) > | **[MatrixNcoeff](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixncoeff)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-ncoeff), dim > | **[MatrixNcoeffDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixncoeffdim)**  |
| typedef [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md)< dim > | **[LinkType](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-linktype)**  |
| typedef [QuadratureDynamic](Classes/structmodel_1_1_quadrature_dynamic.md)< 1, [UniformOpen](Classes/structmodel_1_1_uniform_open.md), 1, 2, 3, 4, 5, 6, 7, 8, 16, 32, 64, 128, 256, 512, 1024 > | **[QuadratureDynamicType](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-quadraturedynamictype)**  |
| typedef [QuadPowDynamic](Classes/structmodel_1_1_quad_pow_dynamic.md)< [pOrder](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-porder), [UniformOpen](Classes/structmodel_1_1_uniform_open.md), 1, 2, 3, 4, 5, 6, 7, 8, 16, 32, 64, 128, 256, 512, 1024 > | **[QuadPowDynamicType](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-quadpowdynamictype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationQuadraturePoint](Classes/structmodel_1_1_dislocation_quadrature_point.md#function-dislocationquadraturepoint)**(const [LinkType](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-linktype) & parentSegment, const int & q, const int & qOrder, const [MatrixNcoeff](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixncoeff) & SFCH, const [MatrixNcoeffDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixncoeffdim) & qH) |
| | **[DislocationQuadraturePoint](Classes/structmodel_1_1_dislocation_quadrature_point.md#function-dislocationquadraturepoint)**(const size_t sourceID_in, const size_t sinkID_in, const int & q, const int & qOrder, const [MatrixNcoeff](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixncoeff) & SFCH, const [MatrixNcoeffDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixncoeffdim) & qH) |
| | **[DislocationQuadraturePoint](Classes/structmodel_1_1_dislocation_quadrature_point.md#function-dislocationquadraturepoint)**() |
| [MatrixDimNdof](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixdimndof) | **[SFgaussEx](Classes/structmodel_1_1_dislocation_quadrature_point.md#function-sfgaussex)**() const |
| void | **[updateForcesAndVelocities](Classes/structmodel_1_1_dislocation_quadrature_point.md#function-updateforcesandvelocities)**(const [LinkType](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-linktype) & parentSegment, const bool & isClimbStep) |
| [MatrixDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixdim) | **[forceToStress](Classes/structmodel_1_1_dislocation_quadrature_point.md#function-forcetostress)**(const [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) & force, const [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) & unitTangent, const [LinkType](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-linktype) & parentSegment) const |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) | **[getGlideVelocity](Classes/structmodel_1_1_dislocation_quadrature_point.md#function-getglidevelocity)**(const [LinkType](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-linktype) & parentSegment, const [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) & r, const [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) & fPK, const [MatrixDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) & rl, const double & dL, const int & inclusionID) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[corder](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-corder)**  |
| constexpr int | **[Ncoeff](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-ncoeff)**  |
| constexpr int | **[pOrder](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-porder)**  |
| constexpr int | **[Ndof](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-ndof)**  |
| const size_t | **[sourceID](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-sourceid)**  |
| const size_t | **[sinkID](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-sinkid)**  |
| const int | **[qID](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-qid)**  |
| const double | **[abscissa](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-abscissa)**  |
| const double | **[weight](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-weight)**  |
| const Eigen::Matrix< double, 1, [Ncoeff](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-ncoeff) > | **[SF](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-sf)**  |
| const [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) | **[r](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-r)**  |
| const [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) | **[ru](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-ru)**  |
| const double | **[j](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-j)**  |
| const [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) | **[rl](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-rl)**  |
| const double | **[dL](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-dl)**  |
| [MatrixDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixdim) | **[internalStress](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-internalstress)**  |
| [MatrixDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-matrixdim) | **[stress](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-stress)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) | **[pkForce](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-pkforce)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) | **[stackingFaultForce](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-stackingfaultforce)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) | **[lineTensionForce](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-linetensionforce)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) | **[velocity](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-velocity)**  |
| double | **[elasticEnergyPerLength](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-elasticenergyperlength)**  |
| double | **[coreEnergyPerLength](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-coreenergyperlength)**  |
| int | **[inclusionID](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-inclusionid)**  |
| std::pair< [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim), [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point.md#typedef-vectordim) > | **[slipVectors](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-slipvectors)**  |
| Eigen::Matrix< double, 1, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim >::mSize > | **[cCD](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-ccd)**  |
| Eigen::Matrix< double, 1, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim >::mSize > | **[cDD](Classes/structmodel_1_1_dislocation_quadrature_point.md#variable-cdd)**  |

## Detailed Description

```cpp
template <int dim>
struct model::DislocationQuadraturePoint;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DislocationQuadraturePoint< dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::DislocationQuadraturePoint< dim >::MatrixDim;
```


### typedef MatrixDimF

```cpp
typedef Eigen::Matrix<float,dim,dim> model::DislocationQuadraturePoint< dim >::MatrixDimF;
```


### typedef MatrixDimNdof

```cpp
typedef Eigen::Matrix<double,dim,Ndof> model::DislocationQuadraturePoint< dim >::MatrixDimNdof;
```


### typedef MatrixNcoeff

```cpp
typedef Eigen::Matrix<double,Ncoeff,Ncoeff> model::DislocationQuadraturePoint< dim >::MatrixNcoeff;
```


### typedef MatrixNcoeffDim

```cpp
typedef Eigen::Matrix<double,Ncoeff,dim> model::DislocationQuadraturePoint< dim >::MatrixNcoeffDim;
```


### typedef LinkType

```cpp
typedef DislocationSegment<dim> model::DislocationQuadraturePoint< dim >::LinkType;
```


### typedef QuadratureDynamicType

```cpp
typedef QuadratureDynamic<1,UniformOpen,1,2,3,4,5,6,7,8,16,32,64,128,256,512,1024> model::DislocationQuadraturePoint< dim >::QuadratureDynamicType;
```


### typedef QuadPowDynamicType

```cpp
typedef QuadPowDynamic<pOrder,UniformOpen,1,2,3,4,5,6,7,8,16,32,64,128,256,512,1024> model::DislocationQuadraturePoint< dim >::QuadPowDynamicType;
```


## Public Functions Documentation

### function DislocationQuadraturePoint

```cpp
DislocationQuadraturePoint(
    const LinkType & parentSegment,
    const int & q,
    const int & qOrder,
    const MatrixNcoeff & SFCH,
    const MatrixNcoeffDim & qH
)
```


### function DislocationQuadraturePoint

```cpp
DislocationQuadraturePoint(
    const size_t sourceID_in,
    const size_t sinkID_in,
    const int & q,
    const int & qOrder,
    const MatrixNcoeff & SFCH,
    const MatrixNcoeffDim & qH
)
```


### function DislocationQuadraturePoint

```cpp
DislocationQuadraturePoint()
```


### function SFgaussEx

```cpp
MatrixDimNdof SFgaussEx() const
```


The MatrixDimNdof matrix of shape functions at the k-th quadrature point


### function updateForcesAndVelocities

```cpp
void updateForcesAndVelocities(
    const LinkType & parentSegment,
    const bool & isClimbStep
)
```


### function forceToStress

```cpp
MatrixDim forceToStress(
    const VectorDim & force,
    const VectorDim & unitTangent,
    const LinkType & parentSegment
) const
```


### function getGlideVelocity

```cpp
static VectorDim getGlideVelocity(
    const LinkType & parentSegment,
    const VectorDim & r,
    const VectorDim & fPK,
    const MatrixDim & S,
    const VectorDim & rl,
    const double & dL,
    const int & inclusionID
)
```


## Public Attributes Documentation

### variable corder

```cpp
static constexpr int corder =0;
```


### variable Ncoeff

```cpp
static constexpr int Ncoeff = SplineBase<dim,corder>::Ncoeff;
```


### variable pOrder

```cpp
static constexpr int pOrder = SplineBase<dim,corder>::pOrder;
```


### variable Ndof

```cpp
static constexpr int Ndof = SplineBase<dim,corder>::Ndof;
```


### variable sourceID

```cpp
const size_t sourceID;
```


### variable sinkID

```cpp
const size_t sinkID;
```


### variable qID

```cpp
const int qID;
```


### variable abscissa

```cpp
const double abscissa;
```


### variable weight

```cpp
const double weight;
```


### variable SF

```cpp
const Eigen::Matrix< double, 1, Ncoeff > SF;
```


### variable r

```cpp
const VectorDim r;
```


### variable ru

```cpp
const VectorDim ru;
```


### variable j

```cpp
const double j;
```


### variable rl

```cpp
const VectorDim rl;
```


### variable dL

```cpp
const double dL;
```


### variable internalStress

```cpp
MatrixDim internalStress;
```


### variable stress

```cpp
MatrixDim stress;
```


### variable pkForce

```cpp
VectorDim pkForce;
```


### variable stackingFaultForce

```cpp
VectorDim stackingFaultForce;
```


### variable lineTensionForce

```cpp
VectorDim lineTensionForce;
```


### variable velocity

```cpp
VectorDim velocity;
```


### variable elasticEnergyPerLength

```cpp
double elasticEnergyPerLength;
```


### variable coreEnergyPerLength

```cpp
double coreEnergyPerLength;
```


### variable inclusionID

```cpp
int inclusionID;
```


### variable slipVectors

```cpp
std::pair< VectorDim, VectorDim > slipVectors;
```


### variable cCD

```cpp
Eigen::Matrix< double, 1, ClusterDynamicsParameters< dim >::mSize > cCD;
```


### variable cDD

```cpp
Eigen::Matrix< double, 1, ClusterDynamicsParameters< dim >::mSize > cDD;
```


-------------------------------

Updated on 2026-07-21 at 19:07:54 +0000