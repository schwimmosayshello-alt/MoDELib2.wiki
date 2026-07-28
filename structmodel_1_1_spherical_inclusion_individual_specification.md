---
title: model::SphericalInclusionIndividualSpecification

---

# model::SphericalInclusionIndividualSpecification






`#include <SphericalInclusionIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md), [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SphericalInclusionIndividualSpecification](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md#function-sphericalinclusionindividualspecification)**() |
| | **[SphericalInclusionIndividualSpecification](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md#function-sphericalinclusionindividualspecification)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< double > | **[radii_SI](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md#variable-radii-si)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[centers](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md#variable-centers)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 *3 > | **[eigenDistortions](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md#variable-eigendistortions)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< double > | **[velocityReductionFactors](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md#variable-velocityreductionfactors)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[phaseIDs](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md#variable-phaseids)**  |
| bool | **[allowOverlap](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md#variable-allowoverlap)**  |
| bool | **[allowOutside](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md#variable-allowoutside)**  |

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

### function SphericalInclusionIndividualSpecification

```cpp
SphericalInclusionIndividualSpecification()
```


### function SphericalInclusionIndividualSpecification

```cpp
SphericalInclusionIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable radii_SI

```cpp
std::vector< double > radii_SI;
```


### variable centers

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > centers;
```


### variable eigenDistortions

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 *3 > eigenDistortions;
```


### variable velocityReductionFactors

```cpp
std::vector< double > velocityReductionFactors;
```


### variable phaseIDs

```cpp
std::vector< int > phaseIDs;
```


### variable allowOverlap

```cpp
bool allowOverlap;
```


### variable allowOutside

```cpp
bool allowOutside;
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000