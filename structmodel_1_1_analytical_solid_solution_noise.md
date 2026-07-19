---
title: model::AnalyticalSolidSolutionNoise

---

# model::AnalyticalSolidSolutionNoise






`#include <AnalyticalSolidSolutionNoise.h>`

Inherits from [model::GlidePlaneNoiseBase< 2 >](Classes/structmodel_1_1_glide_plane_noise_base.md), [model::UniformPeriodicGrid< 2 >](Classes/structmodel_1_1_uniform_periodic_grid.md), std::vector< NoiseType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 2 >::[REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) | **[REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 2 >::[COMPLEX](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-complex) | **[COMPLEX](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-complex)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 2 >::[GridSizeType](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-gridsizetype) | **[GridSizeType](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-gridsizetype)**  |
| typedef [NoiseTraitsBase::GridSpacingType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridspacingtype) | **[GridSpacingType](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-gridspacingtype)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 2 >::[NoiseType](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-noisetype) | **[NoiseType](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-noisetype)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 2 >::[NoiseContainerType](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-noisecontainertype) | **[NoiseContainerType](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-noisecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) | **[S_xy_k](Classes/structmodel_1_1_analytical_solid_solution_noise.md#function-s-xy-k)**([REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) kx, [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) ky, [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) kz) const |
| [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) | **[S_xz_k](Classes/structmodel_1_1_analytical_solid_solution_noise.md#function-s-xz-k)**([REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) kx, [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) ky, [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) kz) const |
| [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) | **[S_yz_k](Classes/structmodel_1_1_analytical_solid_solution_noise.md#function-s-yz-k)**([REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) kx, [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) ky, [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) kz) const |
| | **[AnalyticalSolidSolutionNoise](Classes/structmodel_1_1_analytical_solid_solution_noise.md#function-analyticalsolidsolutionnoise)**(const [std::string](Files/triangle_8cpp.md#variable-string) & tag, const int & seed, const [GridSizeType](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-gridsizetype) & gridSize, const [GridSpacingType](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-gridspacingtype) & gridSpacing, const Eigen::Matrix< double, 2, 2 > & latticeBasis, const double & a_in, const double & a_Cai_in, const double & MSSS) |
| virtual std::array< [COMPLEX](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-complex), 2 > | **[kCorrelations](Classes/structmodel_1_1_analytical_solid_solution_noise.md#function-kcorrelations)**(const Eigen::Matrix< double, 3, 1 > & kv, const Eigen::Matrix< int, 3, 1 > & kvID) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) | **[a](Classes/structmodel_1_1_analytical_solid_solution_noise.md#variable-a)**  |
| const [REAL_SCALAR](Classes/structmodel_1_1_analytical_solid_solution_noise.md#typedef-real-scalar) | **[a_cai](Classes/structmodel_1_1_analytical_solid_solution_noise.md#variable-a-cai)**  |
| const double | **[stressPrefactor](Classes/structmodel_1_1_analytical_solid_solution_noise.md#variable-stressprefactor)**  |

## Additional inherited members

**Public Functions inherited from [model::GlidePlaneNoiseBase< 2 >](Classes/structmodel_1_1_glide_plane_noise_base.md)**

|                | Name           |
| -------------- | -------------- |
| [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) | **[Wk_Cai](Classes/structmodel_1_1_glide_plane_noise_base.md#function-wk-cai)**([REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) kx, [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) ky, [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) kz, [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) a) |
| [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) | **[Wk_Cai_squared](Classes/structmodel_1_1_glide_plane_noise_base.md#function-wk-cai-squared)**([REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) kx, [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) ky, [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) kz, [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) a) |
| [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) | **[W_Cai](Classes/structmodel_1_1_glide_plane_noise_base.md#function-w-cai)**([REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) r2, [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) a) |
| [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) | **[W_t_Cai](Classes/structmodel_1_1_glide_plane_noise_base.md#function-w-t-cai)**([REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) r2, [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) a) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [COMPLEX](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-complex) * > | **[originalKCorrelations](Classes/structmodel_1_1_glide_plane_noise_base.md#function-originalkcorrelations)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [COMPLEX](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-complex) * > | **[noisyKCorrelations](Classes/structmodel_1_1_glide_plane_noise_base.md#function-noisykcorrelations)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [COMPLEX](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-complex) * > & okCorr, std::default_random_engine & generator, std::normal_distribution< [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) > & distribution) const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar) * > | **[realNoise](Classes/structmodel_1_1_glide_plane_noise_base.md#function-realnoise)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [COMPLEX](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-complex) * > & nkCorr) const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [std::vector](Files/infinite_displacement_8m.md#function-vector)< double > > | **[averageNoiseCorrelation](Classes/structmodel_1_1_glide_plane_noise_base.md#function-averagenoisecorrelation)**(const int & reps) const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [std::vector](Files/infinite_displacement_8m.md#function-vector)< double > > | **[sampleAverageNoise](Classes/structmodel_1_1_glide_plane_noise_base.md#function-sampleaveragenoise)**(const int & reps) const |
| | **[GlidePlaneNoiseBase](Classes/structmodel_1_1_glide_plane_noise_base.md#function-glideplanenoisebase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & tag_in, const int & seed_in, const [NoiseTraitsBase::GridSizeType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridsizetype) & gridSize_in, const [NoiseTraitsBase::GridSpacingType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridspacingtype) & gridSpacing_SI_in, const Eigen::Matrix< double, 2, 2 > & latticeBasis) |
| virtual | **[~GlidePlaneNoiseBase](Classes/structmodel_1_1_glide_plane_noise_base.md#function-~glideplanenoisebase)**() |
| void | **[computeRealNoise](Classes/structmodel_1_1_glide_plane_noise_base.md#function-computerealnoise)**() |
| void | **[computeRealNoiseStatistics](Classes/structmodel_1_1_glide_plane_noise_base.md#function-computerealnoisestatistics)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & mat) const |
| [GridSizeType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-gridsizetype) | **[rowAndColIndices](Classes/structmodel_1_1_glide_plane_noise_base.md#function-rowandcolindices)**(const int & storageIndex) const |
| int | **[storageIndex](Classes/structmodel_1_1_glide_plane_noise_base.md#function-storageindex)**(const int & i, const int & j) const |
| void | **[writeFieldSlice](Classes/structmodel_1_1_glide_plane_noise_base.md#function-writefieldslice)**() const |
| const [NoiseContainerType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-noisecontainertype) & | **[noiseVector](Classes/structmodel_1_1_glide_plane_noise_base.md#function-noisevector)**() const |
| [NoiseContainerType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-noisecontainertype) & | **[noiseVector](Classes/structmodel_1_1_glide_plane_noise_base.md#function-noisevector)**() |

**Public Attributes inherited from [model::GlidePlaneNoiseBase< 2 >](Classes/structmodel_1_1_glide_plane_noise_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-tag)**  |
| const int | **[seed](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-seed)**  |
| const [GridSizeType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-gridsizetype) | **[gridSize](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-gridsize)**  |
| const [GridSpacingType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-gridspacingtype) | **[gridSpacing](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-gridspacing)**  |
| const [GridSpacingType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-gridspacingtype) | **[gridLength](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-gridlength)**  |
| const Eigen::Matrix< double, 2, 2 > | **[invTransposeLatticeBasis](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-invtransposelatticebasis)**  |
| const int & | **[NX](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-nx)**  |
| const int & | **[NY](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-ny)**  |
| const int & | **[NZ](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-nz)**  |
| const int | **[NK](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-nk)**  |
| const int | **[NR](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-nr)**  |
| const double & | **[LX](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-lx)**  |
| const double & | **[LY](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-ly)**  |
| const double & | **[LZ](Classes/structmodel_1_1_glide_plane_noise_base.md#variable-lz)**  |

**Public Types inherited from [model::UniformPeriodicGrid< 2 >](Classes/structmodel_1_1_uniform_periodic_grid.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Array< int,dim, 1 > | **[ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi)**  |
| typedef Eigen::Array< double, dim, 1 > | **[ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd)**  |

**Public Functions inherited from [model::UniformPeriodicGrid< 2 >](Classes/structmodel_1_1_uniform_periodic_grid.md)**

|                | Name           |
| -------------- | -------------- |
| | **[UniformPeriodicGrid](Classes/structmodel_1_1_uniform_periodic_grid.md#function-uniformperiodicgrid)**(const [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) & gridSize_in, const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & gridSpacing_in) |
| std::array< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> | **[posToCornerIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postocorneridx)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| std::array< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> | **[posToPeriodicCornerIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoperiodiccorneridx)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) | **[idxToPos](Classes/structmodel_1_1_uniform_periodic_grid.md#function-idxtopos)**(const [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) & idx) const |
| std::array< double, [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> | **[posToWeights](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoweights)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| std::pair< std::array< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)>, std::array< double, [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> > | **[posToPeriodicCornerIdxAndWeights](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoperiodiccorneridxandweights)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > | **[posToIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoidx)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > | **[posToPeriodicIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-postoperiodicidx)**(const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) & localPos) const |
| [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) | **[idxToPeriodicIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-idxtoperiodicidx)**(const [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) & gi) const |
| std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > | **[idxToPeriodicIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-idxtoperiodicidx)**(const std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > & idx) const |
| std::array< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [CTM::pow](Classes/structmodel_1_1_c_t_m.md#function-pow)(2, dim)> | **[cornerIdx](Classes/structmodel_1_1_uniform_periodic_grid.md#function-corneridx)**(const std::pair< [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi), [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) > & idx) |

**Public Attributes inherited from [model::UniformPeriodicGrid< 2 >](Classes/structmodel_1_1_uniform_periodic_grid.md)**

|                | Name           |
| -------------- | -------------- |
| const [ArrayDimI](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimi) | **[gridSize](Classes/structmodel_1_1_uniform_periodic_grid.md#variable-gridsize)**  |
| const [ArrayDimD](Classes/structmodel_1_1_uniform_periodic_grid.md#typedef-arraydimd) | **[gridSpacing](Classes/structmodel_1_1_uniform_periodic_grid.md#variable-gridspacing)**  |


## Public Types Documentation

### typedef REAL_SCALAR

```cpp
typedef NoiseTraits<2>::REAL_SCALAR model::AnalyticalSolidSolutionNoise::REAL_SCALAR;
```


### typedef COMPLEX

```cpp
typedef NoiseTraits<2>::COMPLEX model::AnalyticalSolidSolutionNoise::COMPLEX;
```


### typedef GridSizeType

```cpp
typedef NoiseTraits<2>::GridSizeType model::AnalyticalSolidSolutionNoise::GridSizeType;
```


### typedef GridSpacingType

```cpp
typedef NoiseTraitsBase::GridSpacingType model::AnalyticalSolidSolutionNoise::GridSpacingType;
```


### typedef NoiseType

```cpp
typedef NoiseTraits<2>::NoiseType model::AnalyticalSolidSolutionNoise::NoiseType;
```


### typedef NoiseContainerType

```cpp
typedef NoiseTraits<2>::NoiseContainerType model::AnalyticalSolidSolutionNoise::NoiseContainerType;
```


## Public Functions Documentation

### function S_xy_k

```cpp
REAL_SCALAR S_xy_k(
    REAL_SCALAR kx,
    REAL_SCALAR ky,
    REAL_SCALAR kz
) const
```


### function S_xz_k

```cpp
REAL_SCALAR S_xz_k(
    REAL_SCALAR kx,
    REAL_SCALAR ky,
    REAL_SCALAR kz
) const
```


### function S_yz_k

```cpp
REAL_SCALAR S_yz_k(
    REAL_SCALAR kx,
    REAL_SCALAR ky,
    REAL_SCALAR kz
) const
```


### function AnalyticalSolidSolutionNoise

```cpp
AnalyticalSolidSolutionNoise(
    const std::string & tag,
    const int & seed,
    const GridSizeType & gridSize,
    const GridSpacingType & gridSpacing,
    const Eigen::Matrix< double, 2, 2 > & latticeBasis,
    const double & a_in,
    const double & a_Cai_in,
    const double & MSSS
)
```


### function kCorrelations

```cpp
virtual std::array< COMPLEX, 2 > kCorrelations(
    const Eigen::Matrix< double, 3, 1 > & kv,
    const Eigen::Matrix< int, 3, 1 > & kvID
) const override
```


**Reimplements**: [model::GlidePlaneNoiseBase::kCorrelations](Classes/structmodel_1_1_glide_plane_noise_base.md#function-kcorrelations)


## Public Attributes Documentation

### variable a

```cpp
const REAL_SCALAR a;
```


### variable a_cai

```cpp
const REAL_SCALAR a_cai;
```


### variable stressPrefactor

```cpp
const double stressPrefactor;
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000