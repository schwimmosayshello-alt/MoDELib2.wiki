---

![Diagram](images/structmodel_1_1_dislocation_quadrature_point__coll__graph.jpg)
title: model::DislocationQuadraturePoint

---

# model::DislocationQuadraturePoint



 [More...](#detailed-description)


`#include <DislocationQuadraturePoint.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_dislocation_quadrature_point#typedef-matrixdim)**  |
| typedef Eigen::Matrix< float, dim, dim > | **[MatrixDimF](structmodel_1_1_dislocation_quadrature_point#typedef-matrixdimf)**  |
| typedef Eigen::Matrix< double, dim, [Ndof](structmodel_1_1_dislocation_quadrature_point#variable-ndof) > | **[MatrixDimNdof](structmodel_1_1_dislocation_quadrature_point#typedef-matrixdimndof)**  |
| typedef Eigen::Matrix< double, [Ncoeff](structmodel_1_1_dislocation_quadrature_point#variable-ncoeff), [Ncoeff](structmodel_1_1_dislocation_quadrature_point#variable-ncoeff) > | **[MatrixNcoeff](structmodel_1_1_dislocation_quadrature_point#typedef-matrixncoeff)**  |
| typedef Eigen::Matrix< double, [Ncoeff](structmodel_1_1_dislocation_quadrature_point#variable-ncoeff), dim > | **[MatrixNcoeffDim](structmodel_1_1_dislocation_quadrature_point#typedef-matrixncoeffdim)**  |
| typedef [DislocationSegment](classmodel_1_1_dislocation_segment)< dim > | **[LinkType](structmodel_1_1_dislocation_quadrature_point#typedef-linktype)**  |
| typedef [QuadratureDynamic](structmodel_1_1_quadrature_dynamic)< 1, [UniformOpen](structmodel_1_1_uniform_open), 1, 2, 3, 4, 5, 6, 7, 8, 16, 32, 64, 128, 256, 512, 1024 > | **[QuadratureDynamicType](structmodel_1_1_dislocation_quadrature_point#typedef-quadraturedynamictype)**  |
| typedef [QuadPowDynamic](structmodel_1_1_quad_pow_dynamic)< [pOrder](structmodel_1_1_dislocation_quadrature_point#variable-porder), [UniformOpen](structmodel_1_1_uniform_open), 1, 2, 3, 4, 5, 6, 7, 8, 16, 32, 64, 128, 256, 512, 1024 > | **[QuadPowDynamicType](structmodel_1_1_dislocation_quadrature_point#typedef-quadpowdynamictype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationQuadraturePoint](structmodel_1_1_dislocation_quadrature_point#function-dislocationquadraturepoint)**(const [LinkType](structmodel_1_1_dislocation_quadrature_point#typedef-linktype) & parentSegment, const int & q, const int & qOrder, const [MatrixNcoeff](structmodel_1_1_dislocation_quadrature_point#typedef-matrixncoeff) & SFCH, const [MatrixNcoeffDim](structmodel_1_1_dislocation_quadrature_point#typedef-matrixncoeffdim) & qH) |
| | **[DislocationQuadraturePoint](structmodel_1_1_dislocation_quadrature_point#function-dislocationquadraturepoint)**(const size_t sourceID_in, const size_t sinkID_in, const int & q, const int & qOrder, const [MatrixNcoeff](structmodel_1_1_dislocation_quadrature_point#typedef-matrixncoeff) & SFCH, const [MatrixNcoeffDim](structmodel_1_1_dislocation_quadrature_point#typedef-matrixncoeffdim) & qH) |
| | **[DislocationQuadraturePoint](structmodel_1_1_dislocation_quadrature_point#function-dislocationquadraturepoint)**() |
| [MatrixDimNdof](structmodel_1_1_dislocation_quadrature_point#typedef-matrixdimndof) | **[SFgaussEx](structmodel_1_1_dislocation_quadrature_point#function-sfgaussex)**() const |
| void | **[updateForcesAndVelocities](structmodel_1_1_dislocation_quadrature_point#function-updateforcesandvelocities)**(const [LinkType](structmodel_1_1_dislocation_quadrature_point#typedef-linktype) & parentSegment, const bool & isClimbStep) |
| [MatrixDim](structmodel_1_1_dislocation_quadrature_point#typedef-matrixdim) | **[forceToStress](structmodel_1_1_dislocation_quadrature_point#function-forcetostress)**(const [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) & force, const [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) & unitTangent, const [LinkType](structmodel_1_1_dislocation_quadrature_point#typedef-linktype) & parentSegment) const |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) | **[getGlideVelocity](structmodel_1_1_dislocation_quadrature_point#function-getglidevelocity)**(const [LinkType](structmodel_1_1_dislocation_quadrature_point#typedef-linktype) & parentSegment, const [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) & r, const [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) & fPK, const [MatrixDim](structmodel_1_1_dislocation_quadrature_point#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) & rl, const double & dL, const int & inclusionID) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[corder](structmodel_1_1_dislocation_quadrature_point#variable-corder)**  |
| constexpr int | **[Ncoeff](structmodel_1_1_dislocation_quadrature_point#variable-ncoeff)**  |
| constexpr int | **[pOrder](structmodel_1_1_dislocation_quadrature_point#variable-porder)**  |
| constexpr int | **[Ndof](structmodel_1_1_dislocation_quadrature_point#variable-ndof)**  |
| const size_t | **[sourceID](structmodel_1_1_dislocation_quadrature_point#variable-sourceid)**  |
| const size_t | **[sinkID](structmodel_1_1_dislocation_quadrature_point#variable-sinkid)**  |
| const int | **[qID](structmodel_1_1_dislocation_quadrature_point#variable-qid)**  |
| const double | **[abscissa](structmodel_1_1_dislocation_quadrature_point#variable-abscissa)**  |
| const double | **[weight](structmodel_1_1_dislocation_quadrature_point#variable-weight)**  |
| const Eigen::Matrix< double, 1, [Ncoeff](structmodel_1_1_dislocation_quadrature_point#variable-ncoeff) > | **[SF](structmodel_1_1_dislocation_quadrature_point#variable-sf)**  |
| const [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) | **[r](structmodel_1_1_dislocation_quadrature_point#variable-r)**  |
| const [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) | **[ru](structmodel_1_1_dislocation_quadrature_point#variable-ru)**  |
| const double | **[j](structmodel_1_1_dislocation_quadrature_point#variable-j)**  |
| const [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) | **[rl](structmodel_1_1_dislocation_quadrature_point#variable-rl)**  |
| const double | **[dL](structmodel_1_1_dislocation_quadrature_point#variable-dl)**  |
| [MatrixDim](structmodel_1_1_dislocation_quadrature_point#typedef-matrixdim) | **[internalStress](structmodel_1_1_dislocation_quadrature_point#variable-internalstress)**  |
| [MatrixDim](structmodel_1_1_dislocation_quadrature_point#typedef-matrixdim) | **[stress](structmodel_1_1_dislocation_quadrature_point#variable-stress)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) | **[pkForce](structmodel_1_1_dislocation_quadrature_point#variable-pkforce)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) | **[stackingFaultForce](structmodel_1_1_dislocation_quadrature_point#variable-stackingfaultforce)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) | **[lineTensionForce](structmodel_1_1_dislocation_quadrature_point#variable-linetensionforce)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) | **[velocity](structmodel_1_1_dislocation_quadrature_point#variable-velocity)**  |
| double | **[elasticEnergyPerLength](structmodel_1_1_dislocation_quadrature_point#variable-elasticenergyperlength)**  |
| double | **[coreEnergyPerLength](structmodel_1_1_dislocation_quadrature_point#variable-coreenergyperlength)**  |
| int | **[inclusionID](structmodel_1_1_dislocation_quadrature_point#variable-inclusionid)**  |
| std::pair< [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim), [VectorDim](structmodel_1_1_dislocation_quadrature_point#typedef-vectordim) > | **[slipVectors](structmodel_1_1_dislocation_quadrature_point#variable-slipvectors)**  |
| Eigen::Matrix< double, 1, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim >::mSize > | **[cCD](structmodel_1_1_dislocation_quadrature_point#variable-ccd)**  |
| Eigen::Matrix< double, 1, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim >::mSize > | **[cDD](structmodel_1_1_dislocation_quadrature_point#variable-cdd)**  |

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

Updated on 2026-07-29 at 15:48:48 +0000
