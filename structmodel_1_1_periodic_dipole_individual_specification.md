---
title: model::PeriodicDipoleIndividualSpecification

---

# model::PeriodicDipoleIndividualSpecification






`#include <PeriodicDipoleIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md), [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicDipoleIndividualSpecification](Classes/structmodel_1_1_periodic_dipole_individual_specification.md#function-periodicdipoleindividualspecification)**() |
| | **[PeriodicDipoleIndividualSpecification](Classes/structmodel_1_1_periodic_dipole_individual_specification.md#function-periodicdipoleindividualspecification)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[slipSystemIDs](Classes/structmodel_1_1_periodic_dipole_individual_specification.md#variable-slipsystemids)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[exitFaceIDs](Classes/structmodel_1_1_periodic_dipole_individual_specification.md#variable-exitfaceids)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[dipoleCenters](Classes/structmodel_1_1_periodic_dipole_individual_specification.md#variable-dipolecenters)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< double > | **[dipoleHeights](Classes/structmodel_1_1_periodic_dipole_individual_specification.md#variable-dipoleheights)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[nodesPerLine](Classes/structmodel_1_1_periodic_dipole_individual_specification.md#variable-nodesperline)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< double > | **[glideSteps](Classes/structmodel_1_1_periodic_dipole_individual_specification.md#variable-glidesteps)**  |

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

### function PeriodicDipoleIndividualSpecification

```cpp
PeriodicDipoleIndividualSpecification()
```


### function PeriodicDipoleIndividualSpecification

```cpp
PeriodicDipoleIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable slipSystemIDs

```cpp
std::vector< int > slipSystemIDs;
```


### variable exitFaceIDs

```cpp
std::vector< int > exitFaceIDs;
```


### variable dipoleCenters

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > dipoleCenters;
```


### variable dipoleHeights

```cpp
std::vector< double > dipoleHeights;
```


### variable nodesPerLine

```cpp
std::vector< int > nodesPerLine;
```


### variable glideSteps

```cpp
std::vector< double > glideSteps;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000