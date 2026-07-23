---
title: model::GlidePlaneNoise

---

# model::GlidePlaneNoise






`#include <GlidePlaneNoise.h>`

Inherits from std::map< std::string, std::shared_ptr< GlidePlaneNoiseBase< 2 > > >, std::map< std::string, std::shared_ptr< GlidePlaneNoiseBase< 1 > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_glide_plane_noise.md#typedef-vectordim)**  |
| typedef [NoiseTraitsBase::GridSizeType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridsizetype) | **[GridSizeType](Classes/structmodel_1_1_glide_plane_noise.md#typedef-gridsizetype)**  |
| typedef std::map< [std::string](Files/triangle_8cpp.md#variable-string), std::shared_ptr< [GlidePlaneNoiseBase](Classes/structmodel_1_1_glide_plane_noise_base.md)< 2 > > > | **[SolidSolutionNoiseContainer](Classes/structmodel_1_1_glide_plane_noise.md#typedef-solidsolutionnoisecontainer)**  |
| typedef std::map< [std::string](Files/triangle_8cpp.md#variable-string), std::shared_ptr< [GlidePlaneNoiseBase](Classes/structmodel_1_1_glide_plane_noise_base.md)< 1 > > > | **[StackingFaultNoiseContainer](Classes/structmodel_1_1_glide_plane_noise.md#typedef-stackingfaultnoisecontainer)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GlidePlaneNoise](Classes/structmodel_1_1_glide_plane_noise.md#function-glideplanenoise)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & mat) |
| std::tuple< double, double, double > | **[gridInterp](Classes/structmodel_1_1_glide_plane_noise.md#function-gridinterp)**(const Eigen::Matrix< double, 2, 1 > & localPos) const |
| std::tuple< double, double, double > | **[gridVal](Classes/structmodel_1_1_glide_plane_noise.md#function-gridval)**(const Eigen::Array< int, 2, 1 > & idx) const |
| const [SolidSolutionNoiseContainer](Classes/structmodel_1_1_glide_plane_noise.md#typedef-solidsolutionnoisecontainer) & | **[solidSolutionNoise](Classes/structmodel_1_1_glide_plane_noise.md#function-solidsolutionnoise)**() const |
| [SolidSolutionNoiseContainer](Classes/structmodel_1_1_glide_plane_noise.md#typedef-solidsolutionnoisecontainer) & | **[solidSolutionNoise](Classes/structmodel_1_1_glide_plane_noise.md#function-solidsolutionnoise)**() |
| const [StackingFaultNoiseContainer](Classes/structmodel_1_1_glide_plane_noise.md#typedef-stackingfaultnoisecontainer) & | **[stackingFaultNoise](Classes/structmodel_1_1_glide_plane_noise.md#function-stackingfaultnoise)**() const |
| [StackingFaultNoiseContainer](Classes/structmodel_1_1_glide_plane_noise.md#typedef-stackingfaultnoisecontainer) & | **[stackingFaultNoise](Classes/structmodel_1_1_glide_plane_noise.md#function-stackingfaultnoise)**() |

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::GlidePlaneNoise::VectorDim;
```


### typedef GridSizeType

```cpp
typedef NoiseTraitsBase::GridSizeType model::GlidePlaneNoise::GridSizeType;
```


### typedef SolidSolutionNoiseContainer

```cpp
typedef std::map<std::string,std::shared_ptr<GlidePlaneNoiseBase<2> > > model::GlidePlaneNoise::SolidSolutionNoiseContainer;
```


### typedef StackingFaultNoiseContainer

```cpp
typedef std::map<std::string,std::shared_ptr<GlidePlaneNoiseBase<1> > > model::GlidePlaneNoise::StackingFaultNoiseContainer;
```


## Public Functions Documentation

### function GlidePlaneNoise

```cpp
GlidePlaneNoise(
    const PolycrystallineMaterialBase & mat
)
```


### function gridInterp

```cpp
std::tuple< double, double, double > gridInterp(
    const Eigen::Matrix< double, 2, 1 > & localPos
) const
```


### function gridVal

```cpp
std::tuple< double, double, double > gridVal(
    const Eigen::Array< int, 2, 1 > & idx
) const
```


### function solidSolutionNoise

```cpp
const SolidSolutionNoiseContainer & solidSolutionNoise() const
```


### function solidSolutionNoise

```cpp
SolidSolutionNoiseContainer & solidSolutionNoise()
```


### function stackingFaultNoise

```cpp
const StackingFaultNoiseContainer & stackingFaultNoise() const
```


### function stackingFaultNoise

```cpp
StackingFaultNoiseContainer & stackingFaultNoise()
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000