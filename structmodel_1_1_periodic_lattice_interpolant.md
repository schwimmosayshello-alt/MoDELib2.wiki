---

![Diagram](images/structmodel_1_1_periodic_lattice_interpolant__coll__graph.jpg)
title: model::PeriodicLatticeInterpolant

---

# model::PeriodicLatticeInterpolant



 [More...](#detailed-description)


`#include <PeriodicLatticeInterpolant.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordim)**  |
| typedef Eigen::Matrix< size_t, dim, 1 > | **[VectorDimI](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordim)**  |
| typedef Eigen::Matrix< size_t, dim, 1 > | **[VectorDimI](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordimi)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [std::vector](infinite_displacement_8m#function-vector)< [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) > | **[getSymMatrices](structmodel_1_1_periodic_lattice_interpolant#function-getsymmatrices)**(const int & rotSymm, const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, 1 >> & mirSymm) |
| [std::vector](infinite_displacement_8m#function-vector)< [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) > | **[getSymMatrices](structmodel_1_1_periodic_lattice_interpolant#function-getsymmatrices)**(const int & rotSymm, const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, 1 >> & mirSymm) |
| Eigen::MatrixXd | **[getSinCosCoeffs](structmodel_1_1_periodic_lattice_interpolant#function-getsincoscoeffs)**(const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f) const |
| std::pair< double, double > | **[sinKXcosKX](structmodel_1_1_periodic_lattice_interpolant#function-sinkxcoskx)**(const int & r, const [VectorDim](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordim) & x) const |
| | **[PeriodicLatticeInterpolant](structmodel_1_1_periodic_lattice_interpolant#function-periodiclatticeinterpolant)**(const [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) & A_in, const Eigen::Matrix< double, Eigen::Dynamic, dim > & waveVectors_in, const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f, const int & rotSymm, const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, 1 >> & N) |
| double | **[operator()](structmodel_1_1_periodic_lattice_interpolant#function-operator())**(const [VectorDim](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordim) & x) const |
| Eigen::MatrixXd | **[getSinCosCoeffs](structmodel_1_1_periodic_lattice_interpolant#function-getsincoscoeffs)**(const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f) const |
| std::pair< double, double > | **[sinKXcosKX](structmodel_1_1_periodic_lattice_interpolant#function-sinkxcoskx)**(const int & r, const [VectorDim](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordim) & x) const |
| | **[PeriodicLatticeInterpolant](structmodel_1_1_periodic_lattice_interpolant#function-periodiclatticeinterpolant)**(const [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) & A_in, const Eigen::Matrix< double, Eigen::Dynamic, dim > & waveVectors_in, const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > & f, const int & rotSymm, const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, 1 >> & N) |
| double | **[operator()](structmodel_1_1_periodic_lattice_interpolant#function-operator())**(const [VectorDim](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordim) & x) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) | **[A](structmodel_1_1_periodic_lattice_interpolant#variable-a)**  |
| const [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) | **[B](structmodel_1_1_periodic_lattice_interpolant#variable-b)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim > | **[waveVectors](structmodel_1_1_periodic_lattice_interpolant#variable-wavevectors)**  |
| const [std::vector](infinite_displacement_8m#function-vector)< [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) > | **[symMatrices](structmodel_1_1_periodic_lattice_interpolant#variable-symmatrices)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > | **[points](structmodel_1_1_periodic_lattice_interpolant#variable-points)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[sinCosCoeffs](structmodel_1_1_periodic_lattice_interpolant#variable-sincoscoeffs)**  |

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

Updated on 2026-08-04 at 20:08:53 +0000
