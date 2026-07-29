---

![Diagram](images/structmodel_1_1_dislocation_quadrature_point_i_o__coll__graph.jpg)
title: model::DislocationQuadraturePointIO

---

# model::DislocationQuadraturePointIO



 [More...](#detailed-description)


`#include <DislocationQuadraturePointIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_dislocation_quadrature_point_i_o#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_dislocation_quadrature_point_i_o#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationQuadraturePointIO](structmodel_1_1_dislocation_quadrature_point_i_o#function-dislocationquadraturepointio)**() |
| template <typename DislocationQuadraturePointType \> <br>| **[DislocationQuadraturePointIO](structmodel_1_1_dislocation_quadrature_point_i_o#function-dislocationquadraturepointio)**(const DislocationQuadraturePointType & qPoint) |
| | **[DislocationQuadraturePointIO](structmodel_1_1_dislocation_quadrature_point_i_o#function-dislocationquadraturepointio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[sourceID](structmodel_1_1_dislocation_quadrature_point_i_o#variable-sourceid)**  |
| size_t | **[sinkID](structmodel_1_1_dislocation_quadrature_point_i_o#variable-sinkid)**  |
| int | **[qID](structmodel_1_1_dislocation_quadrature_point_i_o#variable-qid)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point_i_o#typedef-vectordim) | **[r](structmodel_1_1_dislocation_quadrature_point_i_o#variable-r)**  |
| double | **[j](structmodel_1_1_dislocation_quadrature_point_i_o#variable-j)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point_i_o#typedef-vectordim) | **[rl](structmodel_1_1_dislocation_quadrature_point_i_o#variable-rl)**  |
| [MatrixDim](structmodel_1_1_dislocation_quadrature_point_i_o#typedef-matrixdim) | **[stress](structmodel_1_1_dislocation_quadrature_point_i_o#variable-stress)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point_i_o#typedef-vectordim) | **[pkForce](structmodel_1_1_dislocation_quadrature_point_i_o#variable-pkforce)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point_i_o#typedef-vectordim) | **[stackingFaultForce](structmodel_1_1_dislocation_quadrature_point_i_o#variable-stackingfaultforce)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point_i_o#typedef-vectordim) | **[lineTensionForce](structmodel_1_1_dislocation_quadrature_point_i_o#variable-linetensionforce)**  |
| [VectorDim](structmodel_1_1_dislocation_quadrature_point_i_o#typedef-vectordim) | **[velocity](structmodel_1_1_dislocation_quadrature_point_i_o#variable-velocity)**  |
| double | **[elasticEnergyPerLength](structmodel_1_1_dislocation_quadrature_point_i_o#variable-elasticenergyperlength)**  |
| double | **[coreEnergyPerLength](structmodel_1_1_dislocation_quadrature_point_i_o#variable-coreenergyperlength)**  |
| Eigen::Matrix< double, 1, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim >::mSize > | **[cCD](structmodel_1_1_dislocation_quadrature_point_i_o#variable-ccd)**  |
| Eigen::Matrix< double, 1, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim >::mSize > | **[cDD](structmodel_1_1_dislocation_quadrature_point_i_o#variable-cdd)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_dislocation_quadrature_point_i_o#friend-operator<<)**(T & os, const [DislocationQuadraturePointIO](structmodel_1_1_dislocation_quadrature_point_i_o)< dim > & ds)  |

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

Updated on 2026-07-29 at 15:56:19 +0000
