---

![Diagram](images/structmodel_1_1_gamma_surface__inherit__graph.jpg)
title: model::GammaSurface

---

# model::GammaSurface






`#include <GammaSurface.h>`

Inherits from [model::PeriodicLatticeInterpolant< 2 >](structmodel_1_1_periodic_lattice_interpolant)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_gamma_surface#variable-dim), 1 > | **[VectorDim](structmodel_1_1_gamma_surface#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [lowerDim](structmodel_1_1_gamma_surface#variable-lowerdim), 1 > | **[VectorLowerDim](structmodel_1_1_gamma_surface#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< size_t, [lowerDim](structmodel_1_1_gamma_surface#variable-lowerdim), 1 > | **[VectorLowerDimI](structmodel_1_1_gamma_surface#typedef-vectorlowerdimi)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_gamma_surface#variable-dim), [dim](structmodel_1_1_gamma_surface#variable-dim) > | **[MatrixDim](structmodel_1_1_gamma_surface#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, [lowerDim](structmodel_1_1_gamma_surface#variable-lowerdim), [lowerDim](structmodel_1_1_gamma_surface#variable-lowerdim) > | **[MatrixLowerDim](structmodel_1_1_gamma_surface#typedef-matrixlowerdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GammaSurface](structmodel_1_1_gamma_surface#function-gammasurface)**(const [MatrixLowerDim](structmodel_1_1_gamma_surface#typedef-matrixlowerdim) & A, const Eigen::Matrix< double, Eigen::Dynamic, [lowerDim](structmodel_1_1_gamma_surface#variable-lowerdim) > & waveVectors, const Eigen::Matrix< double, Eigen::Dynamic, [lowerDim](structmodel_1_1_gamma_surface#variable-lowerdim)+1 > & f, const int & rotSymm, const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, [lowerDim](structmodel_1_1_gamma_surface#variable-lowerdim), 1 >> & mirSymm) |
| double | **[misfitEnergy](structmodel_1_1_gamma_surface#function-misfitenergy)**(const [VectorLowerDim](structmodel_1_1_gamma_surface#typedef-vectorlowerdim) & b) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_gamma_surface#variable-dim)**  |
| constexpr int | **[lowerDim](structmodel_1_1_gamma_surface#variable-lowerdim)**  |

## Additional inherited members

**Public Types inherited from [model::PeriodicLatticeInterpolant< 2 >](structmodel_1_1_periodic_lattice_interpolant)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< size_t, dim, 1 > | **[VectorDimI](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordimi)**  |
| typedef Eigen::Matrix< size_t, dim, 1 > | **[VectorDimI](structmodel_1_1_periodic_lattice_interpolant#typedef-vectordimi)**  |

**Public Functions inherited from [model::PeriodicLatticeInterpolant< 2 >](structmodel_1_1_periodic_lattice_interpolant)**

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

**Public Attributes inherited from [model::PeriodicLatticeInterpolant< 2 >](structmodel_1_1_periodic_lattice_interpolant)**

|                | Name           |
| -------------- | -------------- |
| const [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) | **[A](structmodel_1_1_periodic_lattice_interpolant#variable-a)**  |
| const [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) | **[B](structmodel_1_1_periodic_lattice_interpolant#variable-b)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim > | **[waveVectors](structmodel_1_1_periodic_lattice_interpolant#variable-wavevectors)**  |
| const [std::vector](infinite_displacement_8m#function-vector)< [MatrixDim](structmodel_1_1_periodic_lattice_interpolant#typedef-matrixdim) > | **[symMatrices](structmodel_1_1_periodic_lattice_interpolant#variable-symmatrices)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > | **[points](structmodel_1_1_periodic_lattice_interpolant#variable-points)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[sinCosCoeffs](structmodel_1_1_periodic_lattice_interpolant#variable-sincoscoeffs)**  |


## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::GammaSurface::VectorDim;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,lowerDim,1> model::GammaSurface::VectorLowerDim;
```


### typedef VectorLowerDimI

```cpp
typedef Eigen::Matrix<size_t,lowerDim,1> model::GammaSurface::VectorLowerDimI;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::GammaSurface::MatrixDim;
```


### typedef MatrixLowerDim

```cpp
typedef Eigen::Matrix<double,lowerDim,lowerDim> model::GammaSurface::MatrixLowerDim;
```


## Public Functions Documentation

### function GammaSurface

```cpp
GammaSurface(
    const MatrixLowerDim & A,
    const Eigen::Matrix< double, Eigen::Dynamic, lowerDim > & waveVectors,
    const Eigen::Matrix< double, Eigen::Dynamic, lowerDim+1 > & f,
    const int & rotSymm,
    const std::vector< Eigen::Matrix< double, lowerDim, 1 >> & mirSymm
)
```


### function misfitEnergy

```cpp
double misfitEnergy(
    const VectorLowerDim & b
) const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


### variable lowerDim

```cpp
static constexpr int lowerDim =dim-1;
```


-------------------------------

Updated on 2026-08-28 at 15:30:38 +0000
