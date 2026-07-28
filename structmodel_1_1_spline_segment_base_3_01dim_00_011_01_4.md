---
title: model::SplineSegmentBase< dim, 1 >

---

# model::SplineSegmentBase< dim, 1 >



 [More...](#detailed-description)


`#include <SplineSegmentBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-ncoeff) > | **[RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-rowncoeff)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-ncoeff)-1 > | **[RowNcoeffu](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-rowncoeffu)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-ncoeff)-2 > | **[RowNcoeffuu](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-rowncoeffuu)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-ncoeff), [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-ncoeff) > | **[MatrixNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-matrixncoeff)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-ncoeff), dim > | **[MatrixNcoeffDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-matrixncoeffdim)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-ncoeff), 1 > | **[VectorNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-vectorncoeff)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-matrixdim)**  |
| typedef std::map< size_t, std::pair< [VectorNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-vectorncoeff), [VectorDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-vectordim) >, std::less< size_t > > | **[H2PmapType](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-h2pmaptype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-rowncoeff) | **[powers](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-powers)**(const double & uin) |
| [RowNcoeffu](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-rowncoeffu) | **[powersDiff1](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-powersdiff1)**(const double & uin) |
| [RowNcoeffuu](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-rowncoeffuu) | **[powersDiff2](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-powersdiff2)**(const double & uin) |
| [MatrixNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-matrixncoeff) | **[sfCoeffs](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-sfcoeffs)**(const double & g) |
| [RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-rowncoeff) | **[sf](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-sf)**(const double & uin, const double & g) |
| [RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-rowncoeff) | **[sfDiff1](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-sfdiff1)**(const double & uin, const double & g) |
| [RowNcoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-rowncoeff) | **[sfDiff2](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-sfdiff2)**(const double & uin, const double & g) |
| template <typename LinkType \> <br>[MatrixNcoeffDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-matrixncoeffdim) | **[hermiteDofs](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-hermitedofs)**(const LinkType & link) |
| template <typename LinkType \> <br>[VectorDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-vectordim) | **[sourceT](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-sourcet)**(const LinkType & link) |
| template <typename LinkType \> <br>[VectorDim](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-vectordim) | **[sinkT](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-sinkt)**(const LinkType & link) |
| template <typename LinkType \> <br>std::pair< Eigen::Matrix< double, [Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-ncoeff), Eigen::Dynamic >, Eigen::Matrix< double, Eigen::Dynamic, dim > > | **[hermite2posMatrix](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-hermite2posmatrix)**(const LinkType & link) |
| template <typename LinkType \> <br>[H2PmapType](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#typedef-h2pmaptype) | **[hermite2posMap](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#function-hermite2posmap)**(const LinkType & link) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[corder](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-corder)**  |
| constexpr int | **[Ncoeff](Classes/structmodel_1_1_spline_segment_base_3_01dim_00_011_01_4.md#variable-ncoeff)**  |

## Detailed Description

```cpp
template <short unsigned int dim>
struct model::SplineSegmentBase< dim, 1 >;
```

## Public Types Documentation

### typedef RowNcoeff

```cpp
typedef Eigen::Matrix<double, 1, Ncoeff> model::SplineSegmentBase< dim, 1 >::RowNcoeff;
```


### typedef RowNcoeffu

```cpp
typedef Eigen::Matrix<double, 1, Ncoeff-1> model::SplineSegmentBase< dim, 1 >::RowNcoeffu;
```


### typedef RowNcoeffuu

```cpp
typedef Eigen::Matrix<double, 1, Ncoeff-2> model::SplineSegmentBase< dim, 1 >::RowNcoeffuu;
```


### typedef MatrixNcoeff

```cpp
typedef Eigen::Matrix<double, Ncoeff, Ncoeff> model::SplineSegmentBase< dim, 1 >::MatrixNcoeff;
```


### typedef MatrixNcoeffDim

```cpp
typedef Eigen::Matrix<double, Ncoeff, dim> model::SplineSegmentBase< dim, 1 >::MatrixNcoeffDim;
```


### typedef VectorNcoeff

```cpp
typedef Eigen::Matrix<double,Ncoeff,1> model::SplineSegmentBase< dim, 1 >::VectorNcoeff;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::SplineSegmentBase< dim, 1 >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::SplineSegmentBase< dim, 1 >::MatrixDim;
```


### typedef H2PmapType

```cpp
typedef std::map<size_t, std::pair<VectorNcoeff,VectorDim>, std::less<size_t> > model::SplineSegmentBase< dim, 1 >::H2PmapType;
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
    const double & uin
)
```


### function powersDiff2

```cpp
static inline RowNcoeffuu powersDiff2(
    const double & uin
)
```


### function sfCoeffs

```cpp
static inline MatrixNcoeff sfCoeffs(
    const double & g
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


The 4xdim matrix of [Hermite](Classes/structmodel_1_1_hermite.md) dof of this spline segment. [P0x P0y P0z; T0x T0y T0z; P1x P1y P1z; T1x T1y T1z]


### function sourceT

```cpp
template <typename LinkType >
static inline VectorDim sourceT(
    const LinkType & link
)
```


### function sinkT

```cpp
template <typename LinkType >
static inline VectorDim sinkT(
    const LinkType & link
)
```


### function hermite2posMatrix

```cpp
template <typename LinkType >
static inline std::pair< Eigen::Matrix< double, Ncoeff, Eigen::Dynamic >, Eigen::Matrix< double, Eigen::Dynamic, dim > > hermite2posMatrix(
    const LinkType & link
)
```


### function hermite2posMap

```cpp
template <typename LinkType >
static inline H2PmapType hermite2posMap(
    const LinkType & link
)
```


## Public Attributes Documentation

### variable corder

```cpp
static constexpr int corder = 1;
```


### variable Ncoeff

```cpp
static constexpr int Ncoeff = 2*(corder+1);
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000