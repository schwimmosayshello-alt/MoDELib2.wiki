---
title: model::PolyhedronInclusionIO

---

# model::PolyhedronInclusionIO



 [More...](#detailed-description)


`#include <PolyhedronInclusionIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename PolyhedronInclusionType \> <br>| **[PolyhedronInclusionIO](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#function-polyhedroninclusionio)**(const PolyhedronInclusionType & ei) |
| | **[PolyhedronInclusionIO](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#function-polyhedroninclusionio)**(const size_t & inclusionID_in, const [MatrixDim](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#typedef-matrixdim) & eT_in, const double & mobilityReduction_in, const int & phaseID_in) |
| | **[PolyhedronInclusionIO](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#function-polyhedroninclusionio)**() |
| | **[PolyhedronInclusionIO](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#function-polyhedroninclusionio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[inclusionID](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#variable-inclusionid)**  |
| [MatrixDim](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#typedef-matrixdim) | **[eT](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#variable-et)**  |
| double | **[mobilityReduction](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#variable-mobilityreduction)**  |
| int | **[phaseID](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#variable-phaseid)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md#friend-operator<<)**(T & os, const [PolyhedronInclusionIO](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md)< dim > & ei)  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::PolyhedronInclusionIO;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::PolyhedronInclusionIO< dim >::MatrixDim;
```


## Public Functions Documentation

### function PolyhedronInclusionIO

```cpp
template <typename PolyhedronInclusionType >
inline PolyhedronInclusionIO(
    const PolyhedronInclusionType & ei
)
```


### function PolyhedronInclusionIO

```cpp
inline PolyhedronInclusionIO(
    const size_t & inclusionID_in,
    const MatrixDim & eT_in,
    const double & mobilityReduction_in,
    const int & phaseID_in
)
```


### function PolyhedronInclusionIO

```cpp
inline PolyhedronInclusionIO()
```


### function PolyhedronInclusionIO

```cpp
inline PolyhedronInclusionIO(
    std::stringstream & ss
)
```


## Public Attributes Documentation

### variable inclusionID

```cpp
size_t inclusionID;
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

    const PolyhedronInclusionIO< dim > & ei
);
```


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000