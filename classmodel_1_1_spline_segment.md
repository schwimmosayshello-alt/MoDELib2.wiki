---
title: model::SplineSegment

---

# model::SplineSegment



 [More...](#detailed-description)


`#include <SplineSegment.h>`

Inherits from [model::ParametricCurve< SplineSegment< _dim, corder >, _dim >](Classes/classmodel_1_1_parametric_curve.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff) > | **[RowNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-rowncoeff)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff)-1 > | **[RowNcoeffu](Classes/classmodel_1_1_spline_segment.md#typedef-rowncoeffu)**  |
| typedef Eigen::Matrix< double, 1, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff)-2 > | **[RowNcoeffuu](Classes/classmodel_1_1_spline_segment.md#typedef-rowncoeffuu)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff), [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff) > | **[MatrixNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-matrixncoeff)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff), [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > | **[MatrixNcoeffDim](Classes/classmodel_1_1_spline_segment.md#typedef-matrixncoeffdim)**  |
| typedef Eigen::Matrix< double, [Ndof](Classes/classmodel_1_1_spline_segment.md#variable-ndof), 1 > | **[VectorNdof](Classes/classmodel_1_1_spline_segment.md#typedef-vectorndof)**  |
| typedef Eigen::Matrix< double, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > | **[MatrixDim](Classes/classmodel_1_1_spline_segment.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), 1 > | **[VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), [Ndof](Classes/classmodel_1_1_spline_segment.md#variable-ndof) > | **[MatrixDimNdof](Classes/classmodel_1_1_spline_segment.md#typedef-matrixdimndof)**  |
| typedef Eigen::Matrix< double, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff), 1 > | **[VectorNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-vectorncoeff)**  |
| typedef Eigen::Matrix< double, [Ndof](Classes/classmodel_1_1_spline_segment.md#variable-ndof), [Ndof](Classes/classmodel_1_1_spline_segment.md#variable-ndof) > | **[MatrixNdof](Classes/classmodel_1_1_spline_segment.md#typedef-matrixndof)**  |
| typedef [SplineSegmentBase](Classes/classmodel_1_1_spline_segment_base.md)< [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), corder > | **[SplineSegmentBaseType](Classes/classmodel_1_1_spline_segment.md#typedef-splinesegmentbasetype)**  |
| typedef [ParametricCurve](Classes/classmodel_1_1_parametric_curve.md)< [SplineSegment](Classes/classmodel_1_1_spline_segment.md)< _dim, corder >, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > | **[ParametricCurveType](Classes/classmodel_1_1_spline_segment.md#typedef-parametriccurvetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SplineSegment](Classes/classmodel_1_1_spline_segment.md#function-splinesegment)**(const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & sourceP_in, const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & sinkP_in) |
| void | **[updateGeometry](Classes/classmodel_1_1_spline_segment.md#function-updategeometry)**() |
| [MatrixNcoeffDim](Classes/classmodel_1_1_spline_segment.md#typedef-matrixncoeffdim) | **[hermiteDofs](Classes/classmodel_1_1_spline_segment.md#function-hermitedofs)**() const |
| std::pair< Eigen::Matrix< double, [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff), Eigen::Dynamic >, Eigen::Matrix< double, Eigen::Dynamic, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim) > > | **[hermite2posMatrix](Classes/classmodel_1_1_spline_segment.md#function-hermite2posmatrix)**() const |
| SplineSegmentBaseType::H2PmapType | **[hermite2posMap](Classes/classmodel_1_1_spline_segment.md#function-hermite2posmap)**() const |
| Eigen::Matrix< double, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff) > | **[hermiteCoefficients](Classes/classmodel_1_1_spline_segment.md#function-hermitecoefficients)**() const |
| Eigen::Matrix< double, [dim](Classes/classmodel_1_1_spline_segment.md#variable-dim), [Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff) > | **[polynomialCoeff](Classes/classmodel_1_1_spline_segment.md#function-polynomialcoeff)**() const |
| [MatrixNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-matrixncoeff) | **[sfCoeffs](Classes/classmodel_1_1_spline_segment.md#function-sfcoeffs)**() const |
| const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & | **[chord](Classes/classmodel_1_1_spline_segment.md#function-chord)**() const |
| const double & | **[chordLength](Classes/classmodel_1_1_spline_segment.md#function-chordlength)**() const |
| const double & | **[chordLengthSquared](Classes/classmodel_1_1_spline_segment.md#function-chordlengthsquared)**() const |
| const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & | **[unitDirection](Classes/classmodel_1_1_spline_segment.md#function-unitdirection)**() const |
| double | **[parametricChordLength](Classes/classmodel_1_1_spline_segment.md#function-parametricchordlength)**() const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_r](Classes/classmodel_1_1_spline_segment.md#function-get-r)**(const double & u) const |
| [RowNcoeff](Classes/classmodel_1_1_spline_segment.md#typedef-rowncoeff) | **[sf](Classes/classmodel_1_1_spline_segment.md#function-sf)**(const double & u) const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_ru](Classes/classmodel_1_1_spline_segment.md#function-get-ru)**(const double & uin) const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_rmu](Classes/classmodel_1_1_spline_segment.md#function-get-rmu)**(const double & uin) const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_ruu](Classes/classmodel_1_1_spline_segment.md#function-get-ruu)**(const double & uin) const |
| [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) | **[get_rmumu](Classes/classmodel_1_1_spline_segment.md#function-get-rmumu)**(const double & uin) const |
| std::pair< double, std::pair< double, [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) > > | **[closestPoint](Classes/classmodel_1_1_spline_segment.md#function-closestpoint)**(const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & P0) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/classmodel_1_1_spline_segment.md#variable-dim)**  |
| constexpr int | **[Ncoeff](Classes/classmodel_1_1_spline_segment.md#variable-ncoeff)**  |
| constexpr int | **[pOrder](Classes/classmodel_1_1_spline_segment.md#variable-porder)**  |
| constexpr int | **[Ndof](Classes/classmodel_1_1_spline_segment.md#variable-ndof)**  |
| constexpr int | **[eigenSize](Classes/classmodel_1_1_spline_segment.md#variable-eigensize)**  |
| double | **[alpha](Classes/classmodel_1_1_spline_segment.md#variable-alpha)**  |
| const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & | **[sourceP](Classes/classmodel_1_1_spline_segment.md#variable-sourcep)**  |
| const [VectorDim](Classes/classmodel_1_1_spline_segment.md#typedef-vectordim) & | **[sinkP](Classes/classmodel_1_1_spline_segment.md#variable-sinkp)**  |

## Additional inherited members

**Public Functions inherited from [model::ParametricCurve< SplineSegment< _dim, corder >, _dim >](Classes/classmodel_1_1_parametric_curve.md)**

|                | Name           |
| -------------- | -------------- |
| double | **[get_j](Classes/classmodel_1_1_parametric_curve.md#function-get-j)**(const double & u) const |
| double | **[get_jSquare](Classes/classmodel_1_1_parametric_curve.md#function-get-jsquare)**(const double & u) const |
| VectorDim | **[get_rl](Classes/classmodel_1_1_parametric_curve.md#function-get-rl)**(const double & u) const |
| double | **[get_ju](Classes/classmodel_1_1_parametric_curve.md#function-get-ju)**(const double & u) const |
| VectorDim | **[get_rll](Classes/classmodel_1_1_parametric_curve.md#function-get-rll)**(const double & u) const |
| double | **[get_kappa](Classes/classmodel_1_1_parametric_curve.md#function-get-kappa)**(const double & u) const<br>the scalar curvature  |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>double | **[arcLength](Classes/classmodel_1_1_parametric_curve.md#function-arclength)**() const |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>VectorDim | **[rm](Classes/classmodel_1_1_parametric_curve.md#function-rm)**() const |
| VectorDim | **[rm_integrand](Classes/classmodel_1_1_parametric_curve.md#function-rm-integrand)**(const double & u) const |


## Detailed Description

```cpp
template <short unsigned int _dim,
short unsigned int corder>
class model::SplineSegment;
```


[A](Classes/class_a.md)[SplineSegment](Classes/classmodel_1_1_spline_segment.md) is a special kind of parametric curve where the position vector can be written as: 

```
r(u)=N(u)*q
```

 where N(u) is a (dim x NdofXsegment) matrix of shape functions and q is a (NdofXsegment x 1) column vector of degrees of freedom, where NdofXsegment= dim x n and n=porder+1 is the number of shape functions: 

```
| N1  0  0              Nn  0  0 |
N= |  0 N1  0   ...  0 Nn  0 |
|  0  0 N1               0  0 Nn |
```

Each shape function is a porder: 

```
[N1 ... Nn]= [1 u ... n^porder] * SFC
```

 where SFC is a n x n matrix of shape function coefficients that in general dependes on the knot vector. It's posible to take advantage of this particular form of shape functions to calculate ruu and ru therefore these functions are redefined here (virtual in [ParametricCurve](Classes/classmodel_1_1_parametric_curve.md)) and the flow chart of their implementation is shown below: 

```
make_UPOWuu()     make_UPOWu()  make_UPOW()
^                                 ^                             ^
|                                 |                             |
make_SFuu()       make_SFu()    make_SF()
^                                 ^                             ^
|                                 |                             |
make_Nuu()                make_Nu()             make_N()
^                                 ^                             ^
|                                 |                             |
make_ruu()                make_ru()             make_r()        (this level is virtual in ParametricCurve)
```

## Public Types Documentation

### typedef RowNcoeff

```cpp
typedef Eigen::Matrix<double, 1, Ncoeff> model::SplineSegment< _dim, corder >::RowNcoeff;
```


### typedef RowNcoeffu

```cpp
typedef Eigen::Matrix<double, 1, Ncoeff-1> model::SplineSegment< _dim, corder >::RowNcoeffu;
```


### typedef RowNcoeffuu

```cpp
typedef Eigen::Matrix<double, 1, Ncoeff-2> model::SplineSegment< _dim, corder >::RowNcoeffuu;
```


### typedef MatrixNcoeff

```cpp
typedef Eigen::Matrix<double, Ncoeff, Ncoeff> model::SplineSegment< _dim, corder >::MatrixNcoeff;
```


### typedef MatrixNcoeffDim

```cpp
typedef Eigen::Matrix<double, Ncoeff, dim> model::SplineSegment< _dim, corder >::MatrixNcoeffDim;
```


### typedef VectorNdof

```cpp
typedef Eigen::Matrix<double, Ndof,1> model::SplineSegment< _dim, corder >::VectorNdof;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::SplineSegment< _dim, corder >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::SplineSegment< _dim, corder >::VectorDim;
```


### typedef MatrixDimNdof

```cpp
typedef Eigen::Matrix<double, dim, Ndof> model::SplineSegment< _dim, corder >::MatrixDimNdof;
```


### typedef VectorNcoeff

```cpp
typedef Eigen::Matrix<double,Ncoeff,1> model::SplineSegment< _dim, corder >::VectorNcoeff;
```


### typedef MatrixNdof

```cpp
typedef Eigen::Matrix<double,Ndof,Ndof> model::SplineSegment< _dim, corder >::MatrixNdof;
```


### typedef SplineSegmentBaseType

```cpp
typedef SplineSegmentBase<dim,corder> model::SplineSegment< _dim, corder >::SplineSegmentBaseType;
```


### typedef ParametricCurveType

```cpp
typedef ParametricCurve<SplineSegment<_dim,corder>,dim> model::SplineSegment< _dim, corder >::ParametricCurveType;
```


## Public Functions Documentation

### function SplineSegment

```cpp
inline SplineSegment(
    const VectorDim & sourceP_in,
    const VectorDim & sinkP_in
)
```


Constructor with Nodes and flow


### function updateGeometry

```cpp
inline void updateGeometry()
```


### function hermiteDofs

```cpp
inline MatrixNcoeffDim hermiteDofs() const
```


### function hermite2posMatrix

```cpp
inline std::pair< Eigen::Matrix< double, Ncoeff, Eigen::Dynamic >, Eigen::Matrix< double, Eigen::Dynamic, dim > > hermite2posMatrix() const
```


### function hermite2posMap

```cpp
inline SplineSegmentBaseType::H2PmapType hermite2posMap() const
```


### function hermiteCoefficients

```cpp
inline Eigen::Matrix< double, dim, Ncoeff > hermiteCoefficients() const
```


### function polynomialCoeff

```cpp
inline Eigen::Matrix< double, dim, Ncoeff > polynomialCoeff() const
```


The matrix of coefficients of the polynomial associated to this [SplineSegmentBase](Classes/classmodel_1_1_spline_segment_base.md). If [C](Classes/class_c.md)=[polynomialCoeff()](Classes/classmodel_1_1_spline_segment.md#function-polynomialcoeff) then the polynomial is: P(u)=C.col(0)+u*C.col(1)+u^2*C.col(2)+...


### function sfCoeffs

```cpp
inline MatrixNcoeff sfCoeffs() const
```


### function chord

```cpp
inline const VectorDim & chord() const
```


the chord vector (source -> sink)


### function chordLength

```cpp
inline const double & chordLength() const
```


the length of the chord vector


### function chordLengthSquared

```cpp
inline const double & chordLengthSquared() const
```


the length of the chord vector


### function unitDirection

```cpp
inline const VectorDim & unitDirection() const
```


the chord vector (source -> sink)


### function parametricChordLength

```cpp
inline double parametricChordLength() const
```


the length of the chord vector to the power alpha


### function get_r

```cpp
inline VectorDim get_r(
    const double & u
) const
```


The position vector at parameter u 

uthe parametrization variable in [0:1] \[ \mathbf{r} = \mathbf{q}\mathbf{H}\mathbf{u} \\ r_i = q_{ik}H_{km}u^{m} = q_{ik} N_k \] with i=0..dim-1, k,m = 0... Ncoeff ACTUALLY IN THE CODE WE HAVE THE TRANSPOSE OF THIS !!!!


### function sf

```cpp
inline RowNcoeff sf(
    const double & u
) const
```


### function get_ru

```cpp
inline VectorDim get_ru(
    const double & uin
) const
```


### function get_rmu

```cpp
inline VectorDim get_rmu(
    const double & uin
) const
```


### function get_ruu

```cpp
inline VectorDim get_ruu(
    const double & uin
) const
```


### function get_rmumu

```cpp
inline VectorDim get_rmumu(
    const double & uin
) const
```


### function closestPoint

```cpp
inline std::pair< double, std::pair< double, VectorDim > > closestPoint(
    const VectorDim & P0
) const
```


P0reference point 

The closesest point to P0 along this segment. The return value is a pair, where pair.first is the parameter value u, and pair.second is the position P of the closest point, so that get_r(u)=P.


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim = _dim;
```


### variable Ncoeff

```cpp
static constexpr int Ncoeff = 2*(corder+1);
```


### variable pOrder

```cpp
static constexpr int pOrder = 2*corder+1;
```


### variable Ndof

```cpp
static constexpr int Ndof = dim*Ncoeff;
```


### variable eigenSize

```cpp
static constexpr int eigenSize =pOrder*pOrder;
```


### variable alpha

```cpp
static double alpha =0.5;
```


### variable sourceP

```cpp
const VectorDim & sourceP;
```


### variable sinkP

```cpp
const VectorDim & sinkP;
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000