---
title: model::SphericalInclusionIO

---

# model::SphericalInclusionIO



 [More...](#detailed-description)


`#include <SphericalInclusionIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_spherical_inclusion_i_o.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_spherical_inclusion_i_o.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename SphericalInclusionType \> <br>| **[SphericalInclusionIO](Classes/structmodel_1_1_spherical_inclusion_i_o.md#function-sphericalinclusionio)**(const SphericalInclusionType & ei) |
| | **[SphericalInclusionIO](Classes/structmodel_1_1_spherical_inclusion_i_o.md#function-sphericalinclusionio)**(const size_t & inclusionID_in, const [VectorDim](Classes/structmodel_1_1_spherical_inclusion_i_o.md#typedef-vectordim) & C_in, const double & a_in, const [MatrixDim](Classes/structmodel_1_1_spherical_inclusion_i_o.md#typedef-matrixdim) & eT_in, const double & mobilityReduction_in, const int & phaseID_in) |
| | **[SphericalInclusionIO](Classes/structmodel_1_1_spherical_inclusion_i_o.md#function-sphericalinclusionio)**() |
| | **[SphericalInclusionIO](Classes/structmodel_1_1_spherical_inclusion_i_o.md#function-sphericalinclusionio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[inclusionID](Classes/structmodel_1_1_spherical_inclusion_i_o.md#variable-inclusionid)**  |
| [VectorDim](Classes/structmodel_1_1_spherical_inclusion_i_o.md#typedef-vectordim) | **[C](Classes/structmodel_1_1_spherical_inclusion_i_o.md#variable-c)**  |
| double | **[a](Classes/structmodel_1_1_spherical_inclusion_i_o.md#variable-a)**  |
| [MatrixDim](Classes/structmodel_1_1_spherical_inclusion_i_o.md#typedef-matrixdim) | **[eT](Classes/structmodel_1_1_spherical_inclusion_i_o.md#variable-et)**  |
| double | **[mobilityReduction](Classes/structmodel_1_1_spherical_inclusion_i_o.md#variable-mobilityreduction)**  |
| int | **[phaseID](Classes/structmodel_1_1_spherical_inclusion_i_o.md#variable-phaseid)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_spherical_inclusion_i_o.md#friend-operator<<)**(T & os, const [SphericalInclusionIO](Classes/structmodel_1_1_spherical_inclusion_i_o.md)< dim > & ei)  |

## Detailed Description

```cpp
template <int dim>
struct model::SphericalInclusionIO;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::SphericalInclusionIO< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::SphericalInclusionIO< dim >::VectorDim;
```


## Public Functions Documentation

### function SphericalInclusionIO

```cpp
template <typename SphericalInclusionType >
inline SphericalInclusionIO(
    const SphericalInclusionType & ei
)
```


### function SphericalInclusionIO

```cpp
inline SphericalInclusionIO(
    const size_t & inclusionID_in,
    const VectorDim & C_in,
    const double & a_in,
    const MatrixDim & eT_in,
    const double & mobilityReduction_in,
    const int & phaseID_in
)
```


### function SphericalInclusionIO

```cpp
inline SphericalInclusionIO()
```


### function SphericalInclusionIO

```cpp
inline SphericalInclusionIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable inclusionID

```cpp
size_t inclusionID;
```


### variable C

```cpp
VectorDim C;
```


### variable a

```cpp
double a;
```


### variable eT

```cpp
MatrixDim eT;
```


### variable mobilityReduction

```cpp
double mobilityReduction;
```


### variable phaseID

```cpp
int phaseID;
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const SphericalInclusionIO< dim > & ei
);
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000