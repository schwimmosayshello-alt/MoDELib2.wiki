---
title: model::SphericalInclusionDensitySpecification

---

# model::SphericalInclusionDensitySpecification






`#include <SphericalInclusionDensitySpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md), [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SphericalInclusionDensitySpecification](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#function-sphericalinclusiondensityspecification)**() |
| | **[SphericalInclusionDensitySpecification](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#function-sphericalinclusiondensityspecification)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-dim)**  |
| double | **[targetDensity](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-targetdensity)**  |
| double | **[diameterLognormalDistribution_M](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-diameterlognormaldistribution-m)**  |
| double | **[diameterLognormalDistribution_S](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-diameterlognormaldistribution-s)**  |
| double | **[diameterLognormalDistribution_A](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-diameterlognormaldistribution-a)**  |
| Eigen::Matrix< double, 1, [dim](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-dim) *[dim](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-dim) > | **[transformationEigenDistortion](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-transformationeigendistortion)**  |
| Eigen::Matrix< double, 1, [dim](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-dim) > | **[patternVector_SI](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-patternvector-si)**  |
| bool | **[allowOverlap](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-allowoverlap)**  |
| bool | **[allowOutside](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-allowoutside)**  |
| double | **[velocityReductionFactor](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-velocityreductionfactor)**  |
| int | **[phaseID](Classes/structmodel_1_1_spherical_inclusion_density_specification.md#variable-phaseid)**  |

## Additional inherited members

**Public Functions inherited from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md#function-microstructurespecificationbase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & type_in, const [std::string](Files/triangle_8cpp.md#variable-string) & style_in) |
| | **[MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md#function-microstructurespecificationbase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & type_in, const [std::string](Files/triangle_8cpp.md#variable-string) & style_in, const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

**Public Attributes inherited from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[type](Classes/structmodel_1_1_microstructure_specification_base.md#variable-type)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[style](Classes/structmodel_1_1_microstructure_specification_base.md#variable-style)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_microstructure_specification_base.md#variable-tag)**  |
| const std::unique_ptr< [TextFileParser](Classes/classmodel_1_1_text_file_parser.md) > | **[parser](Classes/structmodel_1_1_microstructure_specification_base.md#variable-parser)**  |

**Public Functions inherited from [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Public Functions Documentation

### function SphericalInclusionDensitySpecification

```cpp
SphericalInclusionDensitySpecification()
```


### function SphericalInclusionDensitySpecification

```cpp
SphericalInclusionDensitySpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


### variable targetDensity

```cpp
double targetDensity;
```


### variable diameterLognormalDistribution_M

```cpp
double diameterLognormalDistribution_M;
```


### variable diameterLognormalDistribution_S

```cpp
double diameterLognormalDistribution_S;
```


### variable diameterLognormalDistribution_A

```cpp
double diameterLognormalDistribution_A;
```


### variable transformationEigenDistortion

```cpp
Eigen::Matrix< double, 1, dim *dim > transformationEigenDistortion;
```


### variable patternVector_SI

```cpp
Eigen::Matrix< double, 1, dim > patternVector_SI;
```


### variable allowOverlap

```cpp
bool allowOverlap;
```


### variable allowOutside

```cpp
bool allowOutside;
```


### variable velocityReductionFactor

```cpp
double velocityReductionFactor;
```


### variable phaseID

```cpp
int phaseID;
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000