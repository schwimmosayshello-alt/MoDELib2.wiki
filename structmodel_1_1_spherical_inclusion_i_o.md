---

![Diagram](images/structmodel_1_1_spherical_inclusion_i_o__coll__graph.jpg)
title: model::SphericalInclusionIO

---

# model::SphericalInclusionIO



 [More...](#detailed-description)


`#include <SphericalInclusionIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_spherical_inclusion_i_o#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_spherical_inclusion_i_o#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename SphericalInclusionType \> <br>| **[SphericalInclusionIO](structmodel_1_1_spherical_inclusion_i_o#function-sphericalinclusionio)**(const SphericalInclusionType & ei) |
| | **[SphericalInclusionIO](structmodel_1_1_spherical_inclusion_i_o#function-sphericalinclusionio)**(const size_t & inclusionID_in, const [VectorDim](structmodel_1_1_spherical_inclusion_i_o#typedef-vectordim) & C_in, const double & a_in, const [MatrixDim](structmodel_1_1_spherical_inclusion_i_o#typedef-matrixdim) & eT_in, const double & mobilityReduction_in, const int & phaseID_in) |
| | **[SphericalInclusionIO](structmodel_1_1_spherical_inclusion_i_o#function-sphericalinclusionio)**() |
| | **[SphericalInclusionIO](structmodel_1_1_spherical_inclusion_i_o#function-sphericalinclusionio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[inclusionID](structmodel_1_1_spherical_inclusion_i_o#variable-inclusionid)**  |
| [VectorDim](structmodel_1_1_spherical_inclusion_i_o#typedef-vectordim) | **[C](structmodel_1_1_spherical_inclusion_i_o#variable-c)**  |
| double | **[a](structmodel_1_1_spherical_inclusion_i_o#variable-a)**  |
| [MatrixDim](structmodel_1_1_spherical_inclusion_i_o#typedef-matrixdim) | **[eT](structmodel_1_1_spherical_inclusion_i_o#variable-et)**  |
| double | **[mobilityReduction](structmodel_1_1_spherical_inclusion_i_o#variable-mobilityreduction)**  |
| int | **[phaseID](structmodel_1_1_spherical_inclusion_i_o#variable-phaseid)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_spherical_inclusion_i_o#friend-operator<<)**(T & os, const [SphericalInclusionIO](structmodel_1_1_spherical_inclusion_i_o)< dim > & ei)  |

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

Updated on 2026-07-29 at 15:38:55 +0000
