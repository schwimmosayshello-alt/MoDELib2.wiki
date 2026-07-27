---
title: model::DislocationQuadraturePointIO

---

# model::DislocationQuadraturePointIO



 [More...](#detailed-description)


`#include <DislocationQuadraturePointIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationQuadraturePointIO](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#function-dislocationquadraturepointio)**() |
| template <typename DislocationQuadraturePointType \> <br>| **[DislocationQuadraturePointIO](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#function-dislocationquadraturepointio)**(const DislocationQuadraturePointType & qPoint) |
| | **[DislocationQuadraturePointIO](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#function-dislocationquadraturepointio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[sourceID](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-sourceid)**  |
| size_t | **[sinkID](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-sinkid)**  |
| int | **[qID](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-qid)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#typedef-vectordim) | **[r](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-r)**  |
| double | **[j](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-j)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#typedef-vectordim) | **[rl](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-rl)**  |
| [MatrixDim](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#typedef-matrixdim) | **[stress](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-stress)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#typedef-vectordim) | **[pkForce](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-pkforce)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#typedef-vectordim) | **[stackingFaultForce](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-stackingfaultforce)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#typedef-vectordim) | **[lineTensionForce](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-linetensionforce)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#typedef-vectordim) | **[velocity](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-velocity)**  |
| double | **[elasticEnergyPerLength](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-elasticenergyperlength)**  |
| double | **[coreEnergyPerLength](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-coreenergyperlength)**  |
| Eigen::Matrix< double, 1, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim >::mSize > | **[cCD](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-ccd)**  |
| Eigen::Matrix< double, 1, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim >::mSize > | **[cDD](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#variable-cdd)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md#friend-operator<<)**(T & os, const [DislocationQuadraturePointIO](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md)< dim > & ds)  |

## Detailed Description

```cpp
template <int dim>
struct model::DislocationQuadraturePointIO;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DislocationQuadraturePointIO< dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::DislocationQuadraturePointIO< dim >::MatrixDim;
```


## Public Functions Documentation

### function DislocationQuadraturePointIO

```cpp
inline DislocationQuadraturePointIO()
```


### function DislocationQuadraturePointIO

```cpp
template <typename DislocationQuadraturePointType >
inline DislocationQuadraturePointIO(
    const DislocationQuadraturePointType & qPoint
)
```


### function DislocationQuadraturePointIO

```cpp
inline DislocationQuadraturePointIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable sourceID

```cpp
size_t sourceID;
```


### variable sinkID

```cpp
size_t sinkID;
```


### variable qID

```cpp
int qID;
```


### variable r

```cpp
VectorDim r;
```


### variable j

```cpp
double j;
```


### variable rl

```cpp
VectorDim rl;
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


### variable cCD

```cpp
Eigen::Matrix< double, 1, ClusterDynamicsParameters< dim >::mSize > cCD;
```


### variable cDD

```cpp
Eigen::Matrix< double, 1, ClusterDynamicsParameters< dim >::mSize > cDD;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const DislocationQuadraturePointIO< dim > & ds
);
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000