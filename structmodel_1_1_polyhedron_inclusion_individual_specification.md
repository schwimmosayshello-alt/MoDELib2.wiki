---
title: model::PolyhedronInclusionIndividualSpecification

---

# model::PolyhedronInclusionIndividualSpecification






`#include <PolyhedronInclusionIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md), [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PolyhedronInclusionIndividualSpecification](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md#function-polyhedroninclusionindividualspecification)**() |
| | **[PolyhedronInclusionIndividualSpecification](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md#function-polyhedroninclusionindividualspecification)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md#variable-dim)**  |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[mshFile](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md#variable-mshfile)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[X0](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md#variable-x0)**  |
| Eigen::Matrix< double, 3, 3 > | **[F](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md#variable-f)**  |
| Eigen::Matrix< double, 1, 3 *3 > | **[eigenDistortion](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md#variable-eigendistortion)**  |
| double | **[velocityReductionFactor](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md#variable-velocityreductionfactor)**  |
| int | **[phaseID](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md#variable-phaseid)**  |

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

### function PolyhedronInclusionIndividualSpecification

```cpp
PolyhedronInclusionIndividualSpecification()
```


### function PolyhedronInclusionIndividualSpecification

```cpp
PolyhedronInclusionIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


### variable mshFile

```cpp
std::string mshFile;
```


### variable X0

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > X0;
```


### variable F

```cpp
Eigen::Matrix< double, 3, 3 > F;
```


### variable eigenDistortion

```cpp
Eigen::Matrix< double, 1, 3 *3 > eigenDistortion;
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

Updated on 2026-07-28 at 14:36:36 +0000