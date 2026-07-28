---
title: model::PeriodicLatticeInterpolant

---

# model::PeriodicLatticeInterpolant



 [More...](#detailed-description)


`#include <PeriodicLatticeInterpolant.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< size_t, dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< size_t, dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) > | **[getSymMatrices](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-getsymmatrices)**(const int & rotSymm, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, 1 >> & mirSymm) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) > | **[getSymMatrices](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-getsymmatrices)**(const int & rotSymm, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, 1 >> & mirSymm) |
| Eigen::MatrixXd | **[getSinCosCoeffs](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-getsincoscoeffs)**(const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f) const |
| std::pair< double, double > | **[sinKXcosKX](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-sinkxcoskx)**(const int & r, const [VectorDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordim) & x) const |
| | **[PeriodicLatticeInterpolant](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-periodiclatticeinterpolant)**(const [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) & A_in, const Eigen::Matrix< double, Eigen::Dynamic, dim > & waveVectors_in, const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f, const int & rotSymm, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, 1 >> & N) |
| double | **[operator()](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-operator())**(const [VectorDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordim) & x) const |
| Eigen::MatrixXd | **[getSinCosCoeffs](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-getsincoscoeffs)**(const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f) const |
| std::pair< double, double > | **[sinKXcosKX](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-sinkxcoskx)**(const int & r, const [VectorDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordim) & x) const |
| | **[PeriodicLatticeInterpolant](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-periodiclatticeinterpolant)**(const [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) & A_in, const Eigen::Matrix< double, Eigen::Dynamic, dim > & waveVectors_in, const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f, const int & rotSymm, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, 1 >> & N) |
| double | **[operator()](Classes/structmodel_1_1_periodic_lattice_interpolant.md#function-operator())**(const [VectorDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordim) & x) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) | **[A](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-a)**  |
| const [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) | **[B](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-b)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim > | **[waveVectors](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-wavevectors)**  |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) > | **[symMatrices](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-symmatrices)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > | **[points](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-points)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[sinCosCoeffs](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-sincoscoeffs)**  |

## Detailed Description

```cpp
template <int dim>
struct model::PeriodicLatticeInterpolant;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicLatticeInterpolant< dim >::VectorDim;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<size_t,dim,1> model::PeriodicLatticeInterpolant< dim >::VectorDimI;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::PeriodicLatticeInterpolant< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicLatticeInterpolant< dim >::VectorDim;
```


### typedef VectorDimI

```cpp
typedef Eigen::Matrix<size_t,dim,1> model::PeriodicLatticeInterpolant< dim >::VectorDimI;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::PeriodicLatticeInterpolant< dim >::MatrixDim;
```


## Public Functions Documentation

### function getSymMatrices

```cpp
static std::vector< MatrixDim > getSymMatrices(
    const int & rotSymm,
    const std::vector< Eigen::Matrix< double, dim, 1 >> & mirSymm
)
```


### function getSymMatrices

```cpp
static std::vector< MatrixDim > getSymMatrices(
    const int & rotSymm,
    const std::vector< Eigen::Matrix< double, dim, 1 >> & mirSymm
)
```


### function getSinCosCoeffs

```cpp
Eigen::MatrixXd getSinCosCoeffs(
    const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f
) const
```


fMatrix of function values in each row. Each row has dim+1 entries with format x1,x2,... f(x1,x2,...) 

dfMatrix of function derivatives values in each row. Each row has 2*dim+1 entries with format x1,x2,...d1,d2,... dot(grad(f(x1,x2,...)),d)

fMatrix of function values in each row. Each row has dim+1 entries with format x1,x2,... f(x1,x2,...) 

dfMatrix of function derivatives values in each row. Each row has 2*dim+1 entries with format x1,x2,...d1,d2,... dot(grad(f(x1,x2,...)),d)


### function sinKXcosKX

```cpp
std::pair< double, double > sinKXcosKX(
    const int & r,
    const VectorDim & x
) const
```


### function PeriodicLatticeInterpolant

```cpp
PeriodicLatticeInterpolant(
    const MatrixDim & A_in,
    const Eigen::Matrix< double, Eigen::Dynamic, dim > & waveVectors_in,
    const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f,
    const int & rotSymm,
    const std::vector< Eigen::Matrix< double, dim, 1 >> & N
)
```


A_inthe lattice matrix with lattice basis in column 


### function operator()

```cpp
double operator()(
    const VectorDim & x
) const
```


### function getSinCosCoeffs

```cpp
Eigen::MatrixXd getSinCosCoeffs(
    const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f
) const
```


fMatrix of function values in each row. Each row has dim+1 entries with format x1,x2,... f(x1,x2,...) 

dfMatrix of function derivatives values in each row. Each row has 2*dim+1 entries with format x1,x2,...d1,d2,... dot(grad(f(x1,x2,...)),d)

fMatrix of function values in each row. Each row has dim+1 entries with format x1,x2,... f(x1,x2,...) 

dfMatrix of function derivatives values in each row. Each row has 2*dim+1 entries with format x1,x2,...d1,d2,... dot(grad(f(x1,x2,...)),d)


### function sinKXcosKX

```cpp
std::pair< double, double > sinKXcosKX(
    const int & r,
    const VectorDim & x
) const
```


### function PeriodicLatticeInterpolant

```cpp
PeriodicLatticeInterpolant(
    const MatrixDim & A_in,
    const Eigen::Matrix< double, Eigen::Dynamic, dim > & waveVectors_in,
    const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f,
    const int & rotSymm,
    const std::vector< Eigen::Matrix< double, dim, 1 >> & N
)
```


A_inthe lattice matrix with lattice basis in column 


### function operator()

```cpp
double operator()(
    const VectorDim & x
) const
```


## Public Attributes Documentation

### variable A

```cpp
const MatrixDim A;
```


### variable B

```cpp
const MatrixDim B;
```


### variable waveVectors

```cpp
const Eigen::Matrix< double, Eigen::Dynamic, dim > waveVectors;
```


### variable symMatrices

```cpp
const std::vector< MatrixDim > symMatrices;
```


### variable points

```cpp
const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > points;
```


### variable sinCosCoeffs

```cpp
const Eigen::Matrix< double, Eigen::Dynamic, 2 > sinCosCoeffs;
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000