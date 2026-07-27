---
title: model::MDStackingFaultNoise

---

# model::MDStackingFaultNoise






`#include <MDStackingFaultNoise.h>`

Inherits from [model::GlidePlaneNoiseBase< 1 >](Classes/structmodel_1_1_glide_plane_noise_base.md), [model::UniformPeriodicGrid< 2 >](Classes/structmodel_1_1_uniform_periodic_grid.md), std::vector< NoiseType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 1 >::[REAL_SCALAR](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-real-scalar) | **[REAL_SCALAR](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-real-scalar)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 1 >::[COMPLEX](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-complex) | **[COMPLEX](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-complex)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 1 >::[GridSizeType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-gridsizetype) | **[GridSizeType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-gridsizetype)**  |
| typedef [NoiseTraitsBase::GridSpacingType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridspacingtype) | **[GridSpacingType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-gridspacingtype)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 1 >::[NoiseType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-noisetype) | **[NoiseType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-noisetype)**  |
| typedef [NoiseTraits](Classes/structmodel_1_1_noise_traits.md)< 1 >::[NoiseContainerType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-noisecontainertype) | **[NoiseContainerType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-noisecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MDStackingFaultNoise](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#function-mdstackingfaultnoise)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & mat, const [std::string](Files/triangle_8cpp.md#variable-string) & tag, const [std::string](Files/triangle_8cpp.md#variable-string) & correlationFile_in, const int & seed, const [GridSizeType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-gridsizetype) & gridSize, const [GridSpacingType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-gridspacingtype) & gridSpacing, const Eigen::Matrix< double, 2, 2 > & latticeBasis) |
| virtual std::array< [COMPLEX](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-complex), 1 > | **[kCorrelations](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#function-kcorrelations)**(const Eigen::Matrix< double, 3, 1 > & kv, const Eigen::Matrix< int, 3, 1 > & index) const override |
| Eigen::Matrix< double, 2, 2 > | **[invTransitionMatrix](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#function-invtransitionmatrix)**() |
| Eigen::Matrix< double, 2, 2 > | **[nonOrthogonalBasisReader](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#function-nonorthogonalbasisreader)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName_vtk) const |
| void | **[StackingFaultCorrelationReader](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#function-stackingfaultcorrelationreader)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName_vtk, [REAL_SCALAR](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-real-scalar) * Rr, const int & NR) |
| [GridSizeType](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-gridsizetype) | **[readVTKfileDimension](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#function-readvtkfiledimension)**(const char * fname) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [COMPLEX](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-complex) * | **[Rk](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#variable-rk)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[correlationFile](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#variable-correlationfile)**  |
| [REAL_SCALAR](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-real-scalar) | **[eNormFactor](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#variable-enormfactor)**  |
| [REAL_SCALAR](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#typedef-real-scalar) | **[fftScaleFactor](Classes/structmodel_1_1_m_d_stacking_fault_noise.md#variable-fftscalefactor)**  |

## Additional inherited members

**Public Functions inherited from [model::GlidePlaneNoiseBase< 1 >](Classes/structmodel_1_1_glide_plane_noise_base.md)**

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

**Public Attributes inherited from [model::GlidePlaneNoiseBase< 1 >](Classes/structmodel_1_1_glide_plane_noise_base.md)**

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
typedef NoiseTraits<1>::REAL_SCALAR model::MDStackingFaultNoise::REAL_SCALAR;
```


### typedef COMPLEX

```cpp
typedef NoiseTraits<1>::COMPLEX model::MDStackingFaultNoise::COMPLEX;
```


### typedef GridSizeType

```cpp
typedef NoiseTraits<1>::GridSizeType model::MDStackingFaultNoise::GridSizeType;
```


### typedef GridSpacingType

```cpp
typedef NoiseTraitsBase::GridSpacingType model::MDStackingFaultNoise::GridSpacingType;
```


### typedef NoiseType

```cpp
typedef NoiseTraits<1>::NoiseType model::MDStackingFaultNoise::NoiseType;
```


### typedef NoiseContainerType

```cpp
typedef NoiseTraits<1>::NoiseContainerType model::MDStackingFaultNoise::NoiseContainerType;
```


## Public Functions Documentation

### function MDStackingFaultNoise

```cpp
MDStackingFaultNoise(
    const PolycrystallineMaterialBase & mat,
    const std::string & tag,
    const std::string & correlationFile_in,
    const int & seed,
    const GridSizeType & gridSize,
    const GridSpacingType & gridSpacing,
    const Eigen::Matrix< double, 2, 2 > & latticeBasis
)
```


### function kCorrelations

```cpp
virtual std::array< COMPLEX, 1 > kCorrelations(
    const Eigen::Matrix< double, 3, 1 > & kv,
    const Eigen::Matrix< int, 3, 1 > & index
) const override
```


**Reimplements**: [model::GlidePlaneNoiseBase::kCorrelations](Classes/structmodel_1_1_glide_plane_noise_base.md#function-kcorrelations)


### function invTransitionMatrix

```cpp
Eigen::Matrix< double, 2, 2 > invTransitionMatrix()
```


### function nonOrthogonalBasisReader

```cpp
Eigen::Matrix< double, 2, 2 > nonOrthogonalBasisReader(
    const std::string & fileName_vtk
) const
```


### function StackingFaultCorrelationReader

```cpp
void StackingFaultCorrelationReader(
    const std::string & fileName_vtk,
    REAL_SCALAR * Rr,
    const int & NR
)
```


### function readVTKfileDimension

```cpp
GridSizeType readVTKfileDimension(
    const char * fname
)
```


## Public Attributes Documentation

### variable Rk

```cpp
COMPLEX * Rk;
```


### variable correlationFile

```cpp
const std::string correlationFile;
```


### variable eNormFactor

```cpp
REAL_SCALAR eNormFactor;
```


### variable fftScaleFactor

```cpp
REAL_SCALAR fftScaleFactor;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000