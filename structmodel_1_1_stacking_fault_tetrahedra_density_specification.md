---
title: model::StackingFaultTetrahedraDensitySpecification

---

# model::StackingFaultTetrahedraDensitySpecification






`#include <StackingFaultTetrahedraDensitySpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md), [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StackingFaultTetrahedraDensitySpecification](Classes/structmodel_1_1_stacking_fault_tetrahedra_density_specification.md#function-stackingfaulttetrahedradensityspecification)**() |
| | **[StackingFaultTetrahedraDensitySpecification](Classes/structmodel_1_1_stacking_fault_tetrahedra_density_specification.md#function-stackingfaulttetrahedradensityspecification)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| double | **[targetDensity](Classes/structmodel_1_1_stacking_fault_tetrahedra_density_specification.md#variable-targetdensity)**  |
| double | **[sizeDistributionMean](Classes/structmodel_1_1_stacking_fault_tetrahedra_density_specification.md#variable-sizedistributionmean)**  |
| double | **[sizeDistributionStd](Classes/structmodel_1_1_stacking_fault_tetrahedra_density_specification.md#variable-sizedistributionstd)**  |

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

### function StackingFaultTetrahedraDensitySpecification

```cpp
StackingFaultTetrahedraDensitySpecification()
```


### function StackingFaultTetrahedraDensitySpecification

```cpp
StackingFaultTetrahedraDensitySpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable targetDensity

```cpp
double targetDensity;
```


### variable sizeDistributionMean

```cpp
double sizeDistributionMean;
```


### variable sizeDistributionStd

```cpp
double sizeDistributionStd;
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000