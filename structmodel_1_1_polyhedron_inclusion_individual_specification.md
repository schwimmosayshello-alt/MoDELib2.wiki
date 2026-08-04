---

![Diagram](images/structmodel_1_1_polyhedron_inclusion_individual_specification__inherit__graph.jpg)
title: model::PolyhedronInclusionIndividualSpecification

---

# model::PolyhedronInclusionIndividualSpecification






`#include <PolyhedronInclusionIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base), [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PolyhedronInclusionIndividualSpecification](structmodel_1_1_polyhedron_inclusion_individual_specification#function-polyhedroninclusionindividualspecification)**() |
| | **[PolyhedronInclusionIndividualSpecification](structmodel_1_1_polyhedron_inclusion_individual_specification#function-polyhedroninclusionindividualspecification)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_polyhedron_inclusion_individual_specification#variable-dim)**  |
| [std::string](triangle_8cpp#variable-string) | **[mshFile](structmodel_1_1_polyhedron_inclusion_individual_specification#variable-mshfile)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[X0](structmodel_1_1_polyhedron_inclusion_individual_specification#variable-x0)**  |
| Eigen::Matrix< double, 3, 3 > | **[F](structmodel_1_1_polyhedron_inclusion_individual_specification#variable-f)**  |
| Eigen::Matrix< double, 1, 3 *3 > | **[eigenDistortion](structmodel_1_1_polyhedron_inclusion_individual_specification#variable-eigendistortion)**  |
| double | **[velocityReductionFactor](structmodel_1_1_polyhedron_inclusion_individual_specification#variable-velocityreductionfactor)**  |
| int | **[phaseID](structmodel_1_1_polyhedron_inclusion_individual_specification#variable-phaseid)**  |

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

Updated on 2026-08-04 at 20:14:33 +0000
