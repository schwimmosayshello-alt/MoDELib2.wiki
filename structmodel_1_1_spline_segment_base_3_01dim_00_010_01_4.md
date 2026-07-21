---
title: model::SplineSegmentBase< dim, 0 >

---

# model::SplineSegmentBase< dim, 0 >



 [More...](#detailed-description)


`#include <SplineSegmentBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-ncoeff), 1 > | **[VectorNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-vectorncoeff)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-ncoeff) > | **[RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-rowncoeff)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-ncoeff)-1 > | **[RowNcoeffu](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-rowncoeffu)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-ncoeff)-2 > | **[RowNcoeffuu](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-rowncoeffuu)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-ncoeff), [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-ncoeff) > | **[MatrixNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-matrixncoeff)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-ncoeff), dim > | **[MatrixNcoeffDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-matrixncoeffdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-matrixdim)**  |
| typedef std::map< size_t, std::pair< [VectorNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-vectorncoeff), [VectorDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-vectordim) >, std::less< size_t > > | **[H2PmapType](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-h2pmaptype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-rowncoeff) | **[powers](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-powers)**(const double & uin) |
| [RowNcoeffu](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-rowncoeffu) | **[powersDiff1](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-powersdiff1)**(const double & ) |
| [RowNcoeffuu](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-rowncoeffuu) | **[powersDiff2](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-powersdiff2)**(const double & ) |
| [MatrixNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-matrixncoeff) | **[sfCoeffs](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-sfcoeffs)**(const double & ) |
| [RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-rowncoeff) | **[sf](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-sf)**(const double & uin, const double & g) |
| [RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-rowncoeff) | **[sfDiff1](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-sfdiff1)**(const double & uin, const double & g) |
| [RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-rowncoeff) | **[sfDiff2](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-sfdiff2)**(const double & uin, const double & g) |
| template <typename LinkType \> <br>[MatrixNcoeffDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-matrixncoeffdim) | **[hermiteDofs](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-hermitedofs)**(const LinkType & link) |
| template <typename LinkType \> <br>[VectorDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-vectordim) | **[sourceT](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-sourcet)**(const LinkType & ) |
| template <typename LinkType \> <br>[VectorDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#typedef-vectordim) | **[sinkT](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-sinkt)**(const LinkType & ) |
| template <typename LinkType \> <br>Eigen::Matrix< double, dim, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-ncoeff) > | **[hermiteCoefficients](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#function-hermitecoefficients)**(const LinkType & link) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[corder](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-corder)**  |
| constexpr int | **[Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4.md#variable-ncoeff)**  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::SplineSegmentBase< dim, 0 >;
```

## Public Types Documentation

### typedef VectorNcoeff

```cpp
typedef Eigen::Matrix<double,Ncoeff,1> model::SplineSegmentBase< dim, 0 >::VectorNcoeff;
```


### typedef RowNcoeff

```cpp
typedef Eigen::Matrix<double, 1, Ncoeff> model::SplineSegmentBase< dim, 0 >::RowNcoeff;
```


### typedef RowNcoeffu

```cpp
typedef Eigen::Matrix<double, 1, Ncoeff-1> model::SplineSegmentBase< dim, 0 >::RowNcoeffu;
```


### typedef RowNcoeffuu

```cpp
typedef Eigen::Matrix<double, 1, Ncoeff-2> model::SplineSegmentBase< dim, 0 >::RowNcoeffuu;
```


### typedef MatrixNcoeff

```cpp
typedef Eigen::Matrix<double, Ncoeff, Ncoeff> model::SplineSegmentBase< dim, 0 >::MatrixNcoeff;
```


### typedef MatrixNcoeffDim

```cpp
typedef Eigen::Matrix<double, Ncoeff, dim> model::SplineSegmentBase< dim, 0 >::MatrixNcoeffDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::SplineSegmentBase< dim, 0 >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::SplineSegmentBase< dim, 0 >::MatrixDim;
```


### typedef H2PmapType

```cpp
typedef std::map<size_t, std::pair<VectorNcoeff,VectorDim>, std::less<size_t> > model::SplineSegmentBase< dim, 0 >::H2PmapType;
```


## Public Functions Documentation

### function powers

```cpp
static inline RowNcoeff powers(
    const double & uin
)
```


### function powersDiff1

```cpp
static inline RowNcoeffu powersDiff1(
    const double & 
)
```


### function powersDiff2

```cpp
static inline RowNcoeffuu powersDiff2(
    const double & 
)
```


### function sfCoeffs

```cpp
static inline MatrixNcoeff sfCoeffs(
    const double & 
)
```


The matrix of shape function coefficients in [Hermite](Classes/structmodel_1_1_hermite.md) form of this spline segment.


### function sf

```cpp
static inline RowNcoeff sf(
    const double & uin,
    const double & g
)
```


### function sfDiff1

```cpp
static inline RowNcoeff sfDiff1(
    const double & uin,
    const double & g
)
```


### function sfDiff2

```cpp
static inline RowNcoeff sfDiff2(
    const double & uin,
    const double & g
)
```


### function hermiteDofs

```cpp
template <typename LinkType >
static inline MatrixNcoeffDim hermiteDofs(
    const LinkType & link
)
```


The matrix of [Hermite](Classes/structmodel_1_1_hermite.md) dofs of this spline segment. [P0x P0y P0z;P1x P1y P1z]


### function sourceT

```cpp
template <typename LinkType >
static inline VectorDim sourceT(
    const LinkType & 
)
```


### function sinkT

```cpp
template <typename LinkType >
static inline VectorDim sinkT(
    const LinkType & 
)
```


### function hermiteCoefficients

```cpp
template <typename LinkType >
static inline Eigen::Matrix< double, dim, Ncoeff > hermiteCoefficients(
    const LinkType & link
)
```


## Public Attributes Documentation

### variable corder

```cpp
static constexpr int corder = 0;
```


### variable Ncoeff

```cpp
static constexpr int Ncoeff = 2*(corder+1);
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000