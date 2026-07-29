---

![Diagram](images/structmodel_1_1_dislocation_node_i_o__coll__graph.jpg)
title: model::DislocationNodeIO

---

# model::DislocationNodeIO



 [More...](#detailed-description)


`#include <DislocationNodeIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_dislocation_node_i_o#typedef-vectordim)**  |
| typedef Eigen::Array< double, 1, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim >::mSize > | **[ClimbVelocityScalarType](structmodel_1_1_dislocation_node_i_o#typedef-climbvelocityscalartype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename DislocationNodeType \> <br>| **[DislocationNodeIO](structmodel_1_1_dislocation_node_i_o#function-dislocationnodeio)**(const DislocationNodeType & dn) |
| | **[DislocationNodeIO](structmodel_1_1_dislocation_node_i_o#function-dislocationnodeio)**(const size_t & sID_in, const [VectorDim](structmodel_1_1_dislocation_node_i_o#typedef-vectordim) & P_in, const [VectorDim](structmodel_1_1_dislocation_node_i_o#typedef-vectordim) & V_in, const [ClimbVelocityScalarType](structmodel_1_1_dislocation_node_i_o#typedef-climbvelocityscalartype) & climbVelocityScalar_in, const double & velocityReduction_in, const int & meshLocation_in) |
| | **[DislocationNodeIO](structmodel_1_1_dislocation_node_i_o#function-dislocationnodeio)**() |
| | **[DislocationNodeIO](structmodel_1_1_dislocation_node_i_o#function-dislocationnodeio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[sID](structmodel_1_1_dislocation_node_i_o#variable-sid)**  |
| [VectorDim](structmodel_1_1_dislocation_node_i_o#typedef-vectordim) | **[P](structmodel_1_1_dislocation_node_i_o#variable-p)**  |
| [VectorDim](structmodel_1_1_dislocation_node_i_o#typedef-vectordim) | **[V](structmodel_1_1_dislocation_node_i_o#variable-v)**  |
| [ClimbVelocityScalarType](structmodel_1_1_dislocation_node_i_o#typedef-climbvelocityscalartype) | **[climbVelocityScalar](structmodel_1_1_dislocation_node_i_o#variable-climbvelocityscalar)**  |
| double | **[velocityReduction](structmodel_1_1_dislocation_node_i_o#variable-velocityreduction)**  |
| int | **[meshLocation](structmodel_1_1_dislocation_node_i_o#variable-meshlocation)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_dislocation_node_i_o#friend-operator<<)**(T & os, const [DislocationNodeIO](structmodel_1_1_dislocation_node_i_o)< dim > & ds)  |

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

Updated on 2026-07-29 at 15:48:48 +0000
