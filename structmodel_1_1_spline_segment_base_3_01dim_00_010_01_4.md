---

![Diagram](images/structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4__coll__graph.jpg)
title: model::SplineSegmentBase< dim, 0 >

---

# model::SplineSegmentBase< dim, 0 >



 [More...](#detailed-description)


`#include <SplineSegmentBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [Ncoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-ncoeff), 1 > | **[VectorNcoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-vectorncoeff)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-ncoeff) > | **[RowNcoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-rowncoeff)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-ncoeff)-1 > | **[RowNcoeffu](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-rowncoeffu)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-ncoeff)-2 > | **[RowNcoeffuu](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-rowncoeffuu)**  |
| typedef Eigen::Matrix< double, [Ncoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-ncoeff), [Ncoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-ncoeff) > | **[MatrixNcoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-matrixncoeff)**  |
| typedef Eigen::Matrix< double, [Ncoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-ncoeff), dim > | **[MatrixNcoeffDim](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-matrixncoeffdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-matrixdim)**  |
| typedef std::map< size_t, std::pair< [VectorNcoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-vectorncoeff), [VectorDim](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-vectordim) >, std::less< size_t > > | **[H2PmapType](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-h2pmaptype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [RowNcoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-rowncoeff) | **[powers](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-powers)**(const double & uin) |
| [RowNcoeffu](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-rowncoeffu) | **[powersDiff1](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-powersdiff1)**(const double & ) |
| [RowNcoeffuu](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-rowncoeffuu) | **[powersDiff2](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-powersdiff2)**(const double & ) |
| [MatrixNcoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-matrixncoeff) | **[sfCoeffs](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-sfcoeffs)**(const double & ) |
| [RowNcoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-rowncoeff) | **[sf](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-sf)**(const double & uin, const double & g) |
| [RowNcoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-rowncoeff) | **[sfDiff1](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-sfdiff1)**(const double & uin, const double & g) |
| [RowNcoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-rowncoeff) | **[sfDiff2](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-sfdiff2)**(const double & uin, const double & g) |
| template <typename LinkType \> <br>[MatrixNcoeffDim](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-matrixncoeffdim) | **[hermiteDofs](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-hermitedofs)**(const LinkType & link) |
| template <typename LinkType \> <br>[VectorDim](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-vectordim) | **[sourceT](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-sourcet)**(const LinkType & ) |
| template <typename LinkType \> <br>[VectorDim](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#typedef-vectordim) | **[sinkT](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-sinkt)**(const LinkType & ) |
| template <typename LinkType \> <br>Eigen::Matrix< double, dim, [Ncoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-ncoeff) > | **[hermiteCoefficients](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#function-hermitecoefficients)**(const LinkType & link) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[corder](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-corder)**  |
| constexpr int | **[Ncoeff](structmodel_1_1_spline_segment_base_3_01dim_00_010_01_4#variable-ncoeff)**  |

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


The matrix of shape function coefficients in [Hermite](structmodel_1_1_hermite) form of this spline segment.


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


The matrix of [Hermite](structmodel_1_1_hermite) dofs of this spline segment. [P0x P0y P0z;P1x P1y P1z]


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

Updated on 2026-07-29 at 15:53:54 +0000
