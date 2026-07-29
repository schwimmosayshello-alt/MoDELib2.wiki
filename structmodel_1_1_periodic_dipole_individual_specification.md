---

![Diagram](images/structmodel_1_1_periodic_dipole_individual_specification__inherit__graph.jpg)
title: model::PeriodicDipoleIndividualSpecification

---

# model::PeriodicDipoleIndividualSpecification






`#include <PeriodicDipoleIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicDipoleIndividualSpecification](structmodel_1_1_periodic_dipole_individual_specification#function-periodicdipoleindividualspecification)**() |
| | **[PeriodicDipoleIndividualSpecification](structmodel_1_1_periodic_dipole_individual_specification#function-periodicdipoleindividualspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[slipSystemIDs](structmodel_1_1_periodic_dipole_individual_specification#variable-slipsystemids)**  |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[exitFaceIDs](structmodel_1_1_periodic_dipole_individual_specification#variable-exitfaceids)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[dipoleCenters](structmodel_1_1_periodic_dipole_individual_specification#variable-dipolecenters)**  |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[dipoleHeights](structmodel_1_1_periodic_dipole_individual_specification#variable-dipoleheights)**  |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[nodesPerLine](structmodel_1_1_periodic_dipole_individual_specification#variable-nodesperline)**  |
| [std::vector](infinite_displacement_8m#function-vector)< double > | **[glideSteps](structmodel_1_1_periodic_dipole_individual_specification#variable-glidesteps)**  |

## Additional inherited members

**Public Functions inherited from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base#function-microstructurespecificationbase)**(const [std::string](triangle_8cpp#variable-string) & type_in, const [std::string](triangle_8cpp#variable-string) & style_in) |
| | **[MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base#function-microstructurespecificationbase)**(const [std::string](triangle_8cpp#variable-string) & type_in, const [std::string](triangle_8cpp#variable-string) & style_in, const [std::string](triangle_8cpp#variable-string) & fileName) |

**Public Attributes inherited from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[type](structmodel_1_1_microstructure_specification_base#variable-type)**  |
| const [std::string](triangle_8cpp#variable-string) | **[style](structmodel_1_1_microstructure_specification_base#variable-style)**  |
| const [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_microstructure_specification_base#variable-tag)**  |
| const std::unique_ptr< [TextFileParser](classmodel_1_1_text_file_parser) > | **[parser](structmodel_1_1_microstructure_specification_base#variable-parser)**  |

**Public Functions inherited from [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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

Updated on 2026-07-29 at 15:56:19 +0000
