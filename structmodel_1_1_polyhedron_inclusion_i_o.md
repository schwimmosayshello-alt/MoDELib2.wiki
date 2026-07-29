---

![Diagram](images/structmodel_1_1_polyhedron_inclusion_i_o__coll__graph.jpg)
title: model::PolyhedronInclusionIO

---

# model::PolyhedronInclusionIO



 [More...](#detailed-description)


`#include <PolyhedronInclusionIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_polyhedron_inclusion_i_o#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename PolyhedronInclusionType \> <br>| **[PolyhedronInclusionIO](structmodel_1_1_polyhedron_inclusion_i_o#function-polyhedroninclusionio)**(const PolyhedronInclusionType & ei) |
| | **[PolyhedronInclusionIO](structmodel_1_1_polyhedron_inclusion_i_o#function-polyhedroninclusionio)**(const size_t & inclusionID_in, const [MatrixDim](structmodel_1_1_polyhedron_inclusion_i_o#typedef-matrixdim) & eT_in, const double & mobilityReduction_in, const int & phaseID_in) |
| | **[PolyhedronInclusionIO](structmodel_1_1_polyhedron_inclusion_i_o#function-polyhedroninclusionio)**() |
| | **[PolyhedronInclusionIO](structmodel_1_1_polyhedron_inclusion_i_o#function-polyhedroninclusionio)**(std::stringstream & ss) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[inclusionID](structmodel_1_1_polyhedron_inclusion_i_o#variable-inclusionid)**  |
| [MatrixDim](structmodel_1_1_polyhedron_inclusion_i_o#typedef-matrixdim) | **[eT](structmodel_1_1_polyhedron_inclusion_i_o#variable-et)**  |
| double | **[mobilityReduction](structmodel_1_1_polyhedron_inclusion_i_o#variable-mobilityreduction)**  |
| int | **[phaseID](structmodel_1_1_polyhedron_inclusion_i_o#variable-phaseid)**  |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](structmodel_1_1_polyhedron_inclusion_i_o#friend-operator<<)**(T & os, const [PolyhedronInclusionIO](structmodel_1_1_polyhedron_inclusion_i_o)< dim > & ei)  |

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

Updated on 2026-07-29 at 15:48:48 +0000
