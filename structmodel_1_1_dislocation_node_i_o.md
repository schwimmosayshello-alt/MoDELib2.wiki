---
title: model::DislocationNodeIO

---

# model::DislocationNodeIO



 [More...](#detailed-description)


`#include <DislocationNodeIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_node_i_o.md#typedef-vectordim)**  |
| typedef Eigen::Array< double, 1, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim >::mSize > | **[ClimbVelocityScalarType](Classes/structmodel_1_1_dislocation_node_i_o.md#typedef-climbvelocityscalartype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename DislocationNodeType \> <br>| **[DislocationNodeIO](Classes/structmodel_1_1_dislocation_node_i_o.md#function-dislocationnodeio)**(const DislocationNodeType & dn) |
| | **[DislocationNodeIO](Classes/structmodel_1_1_dislocation_node_i_o.md#function-dislocationnodeio)**(const size_t & sID_in, const [VectorDim](Classes/structmodel_1_1_dislocation_node_i_o.md#typedef-vectordim) & P_in, const [VectorDim](Classes/structmodel_1_1_dislocation_node_i_o.md#typedef-vectordim) & V_in, const [ClimbVelocityScalarType](Classes/structmodel_1_1_dislocation_node_i_o.md#typedef-climbvelocityscalartype) & climbVelocityScalar_in, const double & velocityReduction_in, const int & meshLocation_in) |
| | **[DislocationNodeIO](Classes/structmodel_1_1_dislocation_node_i_o.md#function-dislocationnodeio)**() |
| | **[DislocationNodeIO](Classes/structmodel_1_1_dislocation_node_i_o.md#function-dislocationnodeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[sID](Classes/structmodel_1_1_dislocation_node_i_o.md#variable-sid)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_node_i_o.md#typedef-vectordim) | **[P](Classes/structmodel_1_1_dislocation_node_i_o.md#variable-p)**  |
| [VectorDim](Classes/structmodel_1_1_dislocation_node_i_o.md#typedef-vectordim) | **[V](Classes/structmodel_1_1_dislocation_node_i_o.md#variable-v)**  |
| [ClimbVelocityScalarType](Classes/structmodel_1_1_dislocation_node_i_o.md#typedef-climbvelocityscalartype) | **[climbVelocityScalar](Classes/structmodel_1_1_dislocation_node_i_o.md#variable-climbvelocityscalar)**  |
| double | **[velocityReduction](Classes/structmodel_1_1_dislocation_node_i_o.md#variable-velocityreduction)**  |
| int | **[meshLocation](Classes/structmodel_1_1_dislocation_node_i_o.md#variable-meshlocation)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_dislocation_node_i_o.md#friend-operator<<)**(T & os, const [DislocationNodeIO](Classes/structmodel_1_1_dislocation_node_i_o.md)< dim > & ds)  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::DislocationNodeIO;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DislocationNodeIO< dim >::VectorDim;
```


### typedef ClimbVelocityScalarType

```cpp
typedef Eigen::Array<double,1,ClusterDynamicsParameters<dim>::mSize> model::DislocationNodeIO< dim >::ClimbVelocityScalarType;
```


## Public Functions Documentation

### function DislocationNodeIO

```cpp
template <typename DislocationNodeType >
inline DislocationNodeIO(
    const DislocationNodeType & dn
)
```


### function DislocationNodeIO

```cpp
inline DislocationNodeIO(
    const size_t & sID_in,
    const VectorDim & P_in,
    const VectorDim & V_in,
    const ClimbVelocityScalarType & climbVelocityScalar_in,
    const double & velocityReduction_in,
    const int & meshLocation_in
)
```


### function DislocationNodeIO

```cpp
inline DislocationNodeIO()
```


### function DislocationNodeIO

```cpp
inline DislocationNodeIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable sID

```cpp
size_t sID;
```


### variable P

```cpp
VectorDim P;
```


### variable V

```cpp
VectorDim V;
```


### variable climbVelocityScalar

```cpp
ClimbVelocityScalarType climbVelocityScalar;
```


### variable velocityReduction

```cpp
double velocityReduction;
```


### variable meshLocation

```cpp
int meshLocation;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const DislocationNodeIO< dim > & ds
);
```


-------------------------------

Updated on 2026-07-21 at 19:07:54 +0000