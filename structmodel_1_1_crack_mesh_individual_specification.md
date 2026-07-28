---
title: model::CrackMeshIndividualSpecification

---

# model::CrackMeshIndividualSpecification






`#include <CrackMeshIndividualSpecification.h>`

Inherits from [model::MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md), [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_crack_mesh_individual_specification.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CrackMeshIndividualSpecification](Classes/structmodel_1_1_crack_mesh_individual_specification.md#function-crackmeshindividualspecification)**() |
| | **[CrackMeshIndividualSpecification](Classes/structmodel_1_1_crack_mesh_individual_specification.md#function-crackmeshindividualspecification)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[nodes](Classes/structmodel_1_1_crack_mesh_individual_specification.md#variable-nodes)**  |
| Eigen::Matrix< double, Eigen::Dynamic, 3 > | **[burgers](Classes/structmodel_1_1_crack_mesh_individual_specification.md#variable-burgers)**  |
| Eigen::Matrix< int, Eigen::Dynamic, 3 > | **[triangles](Classes/structmodel_1_1_crack_mesh_individual_specification.md#variable-triangles)**  |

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


## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::CrackMeshIndividualSpecification::VectorDim;
```


## Public Functions Documentation

### function CrackMeshIndividualSpecification

```cpp
CrackMeshIndividualSpecification()
```


### function CrackMeshIndividualSpecification

```cpp
CrackMeshIndividualSpecification(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable nodes

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > nodes;
```


### variable burgers

```cpp
Eigen::Matrix< double, Eigen::Dynamic, 3 > burgers;
```


### variable triangles

```cpp
Eigen::Matrix< int, Eigen::Dynamic, 3 > triangles;
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000