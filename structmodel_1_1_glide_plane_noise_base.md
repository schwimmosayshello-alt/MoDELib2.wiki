---
title: model::GlidePlaneNoiseBase

---

# model::GlidePlaneNoiseBase



 [More...](#detailed-description)


`#include <GlidePlaneNoiseBase.h>`

Inherits from [model::UniformPeriodicGrid< 2 >](Classes/structmodel_1_1_uniform_periodic_grid.md), std::vector< NoiseType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [NoiseTraitsBase::REAL_SCALAR](Classes/structmodel_1_1_noise_traits_base.md#typedef-real-scalar) | **[REAL_SCALAR](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-real-scalar)**  |
| typedef [NoiseTraitsBase::COMPLEX](Classes/structmodel_1_1_noise_traits_base.md#typedef-complex) | **[COMPLEX](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-complex)**  |
| typedef [NoiseTraitsBase::GridSizeType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridsizetype) | **[GridSizeType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-gridsizetype)**  |
| typedef [NoiseTraitsBase::GridSpacingType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridspacingtype) | **[GridSpacingType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-gridspacingtype)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< [N](Files/test_straight_exp_8m.md#variable-n) >::[NoiseType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-noisetype) | **[NoiseType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-noisetype)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< [N](Files/test_straight_exp_8m.md#variable-n) >::[NoiseContainerType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-noisecontainertype) | **[NoiseContainerType](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-noisecontainertype)**  |

## Public Functions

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
| virtual std::array< [COMPLEX](Classes/structmodel_1_1_glide_plane_noise_base.md#typedef-complex), [N](Files/test_straight_exp_8m.md#variable-n) > | **[kCorrelations](Classes/structmodel_1_1_glide_plane_noise_base.md#function-kcorrelations)**(const Eigen::Matrix< double, 3, 1 > & k, const Eigen::Matrix< int, 3, 1 > & kID) const |

## Public Attributes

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

## Additional inherited members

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


## Detailed Description

```cpp
template <int N>
struct model::GlidePlaneNoiseBase;
```

## Public Types Documentation

### typedef REAL_SCALAR

```cpp
typedef NoiseTraitsBase::REAL_SCALAR model::GlidePlaneNoiseBase< N >::REAL_SCALAR;
```


### typedef COMPLEX

```cpp
typedef NoiseTraitsBase::COMPLEX model::GlidePlaneNoiseBase< N >::COMPLEX;
```


### typedef GridSizeType

```cpp
typedef NoiseTraitsBase::GridSizeType model::GlidePlaneNoiseBase< N >::GridSizeType;
```


### typedef GridSpacingType

```cpp
typedef NoiseTraitsBase::GridSpacingType model::GlidePlaneNoiseBase< N >::GridSpacingType;
```


### typedef NoiseType

```cpp
typedef NoiseTraits<N>::NoiseType model::GlidePlaneNoiseBase< N >::NoiseType;
```


### typedef NoiseContainerType

```cpp
typedef NoiseTraits<N>::NoiseContainerType model::GlidePlaneNoiseBase< N >::NoiseContainerType;
```


## Public Functions Documentation

### function Wk_Cai

```cpp
static REAL_SCALAR Wk_Cai(
    REAL_SCALAR kx,
    REAL_SCALAR ky,
    REAL_SCALAR kz,
    REAL_SCALAR a
)
```


### function Wk_Cai_squared

```cpp
static REAL_SCALAR Wk_Cai_squared(
    REAL_SCALAR kx,
    REAL_SCALAR ky,
    REAL_SCALAR kz,
    REAL_SCALAR a
)
```


### function W_Cai

```cpp
static REAL_SCALAR W_Cai(
    REAL_SCALAR r2,
    REAL_SCALAR a
)
```


### function W_t_Cai

```cpp
static REAL_SCALAR W_t_Cai(
    REAL_SCALAR r2,
    REAL_SCALAR a
)
```


### function originalKCorrelations

```cpp
std::vector< COMPLEX * > originalKCorrelations() const
```


### function noisyKCorrelations

```cpp
std::vector< COMPLEX * > noisyKCorrelations(
    const std::vector< COMPLEX * > & okCorr,
    std::default_random_engine & generator,
    std::normal_distribution< REAL_SCALAR > & distribution
) const
```


### function realNoise

```cpp
std::vector< REAL_SCALAR * > realNoise(
    const std::vector< COMPLEX * > & nkCorr
) const
```


### function averageNoiseCorrelation

```cpp
std::vector< std::vector< double > > averageNoiseCorrelation(
    const int & reps
) const
```


### function sampleAverageNoise

```cpp
std::vector< std::vector< double > > sampleAverageNoise(
    const int & reps
) const
```


### function GlidePlaneNoiseBase

```cpp
GlidePlaneNoiseBase(
    const std::string & tag_in,
    const int & seed_in,
    const NoiseTraitsBase::GridSizeType & gridSize_in,
    const NoiseTraitsBase::GridSpacingType & gridSpacing_SI_in,
    const Eigen::Matrix< double, 2, 2 > & latticeBasis
)
```


### function ~GlidePlaneNoiseBase

```cpp
inline virtual ~GlidePlaneNoiseBase()
```


### function computeRealNoise

```cpp
void computeRealNoise()
```


### function computeRealNoiseStatistics

```cpp
void computeRealNoiseStatistics(
    const PolycrystallineMaterialBase & mat
) const
```


### function rowAndColIndices

```cpp
GridSizeType rowAndColIndices(
    const int & storageIndex
) const
```


### function storageIndex

```cpp
int storageIndex(
    const int & i,
    const int & j
) const
```


localPosthe position vector on the grid 

The grid index periodically wrapped within the gridSize bounds


### function writeFieldSlice

```cpp
void writeFieldSlice() const
```


### function noiseVector

```cpp
const NoiseContainerType & noiseVector() const
```


### function noiseVector

```cpp
NoiseContainerType & noiseVector()
```


### function kCorrelations

```cpp
inline virtual std::array< COMPLEX, N > kCorrelations(
    const Eigen::Matrix< double, 3, 1 > & k,
    const Eigen::Matrix< int, 3, 1 > & kID
) const
```


**Reimplemented by**: [model::MDStackingFaultNoise::kCorrelations](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#function-kcorrelations), [model::AnalyticalSolidSolutionNoise::kCorrelations](Classes/structmodel_1_1_analytical_solid_solution_noise.md#function-kcorrelations), [model::MDSolidSolutionNoise::kCorrelations](Classes/structmodel_1_1_m_d_solid_solution_noise.md#function-kcorrelations)


## Public Attributes Documentation

### variable tag

```cpp
const std::string tag;
```


### variable seed

```cpp
const int seed;
```


### variable gridSize

```cpp
const GridSizeType gridSize;
```


### variable gridSpacing

```cpp
const GridSpacingType gridSpacing;
```


### variable gridLength

```cpp
const GridSpacingType gridLength;
```


### variable invTransposeLatticeBasis

```cpp
const Eigen::Matrix< double, 2, 2 > invTransposeLatticeBasis;
```


### variable NX

```cpp
const int & NX;
```


### variable NY

```cpp
const int & NY;
```


### variable NZ

```cpp
const int & NZ;
```


### variable NK

```cpp
const int NK;
```


### variable NR

```cpp
const int NR;
```


### variable LX

```cpp
const double & LX;
```


### variable LY

```cpp
const double & LY;
```


### variable LZ

```cpp
const double & LZ;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000