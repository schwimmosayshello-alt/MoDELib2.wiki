---
title: model::GammaSurface

---

# model::GammaSurface






`#include <GammaSurface.h>`

Inherits from [model::PeriodicLatticeInterpolant< 2 >](Classes/structmodel_1_1_periodic_lattice_interpolant.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_gamma_surface.md#variable-dim), 1 > | **[VectorDim](Classes/structmodel_1_1_gamma_surface.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [lowerDim](Classes/structmodel_1_1_gamma_surface.md#variable-lowerdim), 1 > | **[VectorLowerDim](Classes/structmodel_1_1_gamma_surface.md#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< size_t, [lowerDim](Classes/structmodel_1_1_gamma_surface.md#variable-lowerdim), 1 > | **[VectorLowerDimI](Classes/structmodel_1_1_gamma_surface.md#typedef-vectorlowerdimi)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_gamma_surface.md#variable-dim), [dim](Classes/structmodel_1_1_gamma_surface.md#variable-dim) > | **[MatrixDim](Classes/structmodel_1_1_gamma_surface.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, [lowerDim](Classes/structmodel_1_1_gamma_surface.md#variable-lowerdim), [lowerDim](Classes/structmodel_1_1_gamma_surface.md#variable-lowerdim) > | **[MatrixLowerDim](Classes/structmodel_1_1_gamma_surface.md#typedef-matrixlowerdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GammaSurface](Classes/structmodel_1_1_gamma_surface.md#function-gammasurface)**(const [MatrixLowerDim](Classes/structmodel_1_1_gamma_surface.md#typedef-matrixlowerdim) & A, const Eigen::Matrix< double, Eigen::Dynamic, [lowerDim](Classes/structmodel_1_1_gamma_surface.md#variable-lowerdim) > & waveVectors, const Eigen::Matrix< double, Eigen::Dynamic, [lowerDim](Classes/structmodel_1_1_gamma_surface.md#variable-lowerdim)+1 > & f, const int & rotSymm, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, [lowerDim](Classes/structmodel_1_1_gamma_surface.md#variable-lowerdim), 1 >> & mirSymm) |
| double | **[misfitEnergy](Classes/structmodel_1_1_gamma_surface.md#function-misfitenergy)**(const [VectorLowerDim](Classes/structmodel_1_1_gamma_surface.md#typedef-vectorlowerdim) & b) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_gamma_surface.md#variable-dim)**  |
| constexpr int | **[lowerDim](Classes/structmodel_1_1_gamma_surface.md#variable-lowerdim)**  |

## Additional inherited members

**Public Types inherited from [model::PeriodicLatticeInterpolant< 2 >](Classes/structmodel_1_1_periodic_lattice_interpolant.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< size_t, dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordimi)**  |
| typedef Eigen::Matrix< size_t, dim, 1 > | **[VectorDimI](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-vectordimi)**  |

**Public Functions inherited from [model::PeriodicLatticeInterpolant< 2 >](Classes/structmodel_1_1_periodic_lattice_interpolant.md)**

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

**Public Attributes inherited from [model::PeriodicLatticeInterpolant< 2 >](Classes/structmodel_1_1_periodic_lattice_interpolant.md)**

|                | Name           |
| -------------- | -------------- |
| const [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) | **[A](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-a)**  |
| const [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) | **[B](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-b)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim > | **[waveVectors](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-wavevectors)**  |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [MatrixDim](Classes/structmodel_1_1_periodic_lattice_interpolant.md#typedef-matrixdim) > | **[symMatrices](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-symmatrices)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, dim+1 > | **[points](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-points)**  |
| const Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[sinCosCoeffs](Classes/structmodel_1_1_periodic_lattice_interpolant.md#variable-sincoscoeffs)**  |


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

Updated on 2026-07-28 at 15:02:38 +0000