---
title: model::PrismaticLoopDensitySpecification

---

# model::PrismaticLoopDensitySpecification






`#include <PrismaticLoopDensitySpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md), [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PrismaticLoopDensitySpecification](Classes/structmodel_1_1_prismatic_loop_density_specification.md#function-prismaticloopdensityspecification)**() |
| | **[PrismaticLoopDensitySpecification](Classes/structmodel_1_1_prismatic_loop_density_specification.md#function-prismaticloopdensityspecification)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| double | **[targetDensity](Classes/structmodel_1_1_prismatic_loop_density_specification.md#variable-targetdensity)**  |
| double | **[radiusDistributionMean](Classes/structmodel_1_1_prismatic_loop_density_specification.md#variable-radiusdistributionmean)**  |
| double | **[radiusDistributionStd](Classes/structmodel_1_1_prismatic_loop_density_specification.md#variable-radiusdistributionstd)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[allowedGrainIDs](Classes/structmodel_1_1_prismatic_loop_density_specification.md#variable-allowedgrainids)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[allowedSlipSystemIDs](Classes/structmodel_1_1_prismatic_loop_density_specification.md#variable-allowedslipsystemids)**  |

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

### function PrismaticLoopDensitySpecification

```cpp
PrismaticLoopDensitySpecification()
```


### function PrismaticLoopDensitySpecification

```cpp
PrismaticLoopDensitySpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable targetDensity

```cpp
double targetDensity;
```


### variable radiusDistributionMean

```cpp
double radiusDistributionMean;
```


### variable radiusDistributionStd

```cpp
double radiusDistributionStd;
```


### variable allowedGrainIDs

```cpp
std::vector< int > allowedGrainIDs;
```


### variable allowedSlipSystemIDs

```cpp
std::vector< int > allowedSlipSystemIDs;
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000