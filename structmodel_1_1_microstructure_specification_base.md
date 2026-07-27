---
title: model::MicrostructureSpecificationBase

---

# model::MicrostructureSpecificationBase






`#include <MicrostructureSpecificationBase.h>`

Inherits from [model::StaticID< MicrostructureSpecificationBase >](Classes/classmodel_1_1_static_i_d.md)

Inherited by [model::CircularCrackIndividualSpecification](Classes/structmodel_1_1_circular_crack_individual_specification.md), [model::CrackMeshIndividualSpecification](Classes/structmodel_1_1_crack_mesh_individual_specification.md), [model::FrankLoopsDensitySpecification](Classes/structmodel_1_1_frank_loops_density_specification.md), [model::FrankLoopsIndividualSpecification](Classes/structmodel_1_1_frank_loops_individual_specification.md), [model::PeriodicDipoleDensitySpecification](Classes/structmodel_1_1_periodic_dipole_density_specification.md), [model::PeriodicDipoleIndividualSpecification](Classes/structmodel_1_1_periodic_dipole_individual_specification.md), [model::PlanarLoopIndividualSpecification](Classes/structmodel_1_1_planar_loop_individual_specification.md), [model::PolyhedronInclusionIndividualSpecification](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md), [model::PrismaticLoopDensitySpecification](Classes/structmodel_1_1_prismatic_loop_density_specification.md), [model::PrismaticLoopIndividualSpecification](Classes/structmodel_1_1_prismatic_loop_individual_specification.md), [model::ShearLoopDensitySpecification](Classes/structmodel_1_1_shear_loop_density_specification.md), [model::ShearLoopIndividualSpecification](Classes/structmodel_1_1_shear_loop_individual_specification.md), [model::SphericalInclusionDensitySpecification](Classes/structmodel_1_1_spherical_inclusion_density_specification.md), [model::SphericalInclusionIndividualSpecification](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md), [model::StackingFaultTetrahedraDensitySpecification](Classes/structmodel_1_1_stacking_fault_tetrahedra_density_specification.md), [model::StackingFaultTetrahedraIndividualSpecification](Classes/structmodel_1_1_stacking_fault_tetrahedra_individual_specification.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md#function-microstructurespecificationbase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & type_in, const [std::string](Files/triangle_8cpp.md#variable-string) & style_in) |
| | **[MicrostructureSpecificationBase](Classes/structmodel_1_1_microstructure_specification_base.md#function-microstructurespecificationbase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & type_in, const [std::string](Files/triangle_8cpp.md#variable-string) & style_in, const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[type](Classes/structmodel_1_1_microstructure_specification_base.md#variable-type)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[style](Classes/structmodel_1_1_microstructure_specification_base.md#variable-style)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_microstructure_specification_base.md#variable-tag)**  |
| const std::unique_ptr< [TextFileParser](Classes/classmodel_1_1_text_file_parser.md) > | **[parser](Classes/structmodel_1_1_microstructure_specification_base.md#variable-parser)**  |

## Additional inherited members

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

### function MicrostructureSpecificationBase

```cpp
MicrostructureSpecificationBase(
    const std::string & type_in,
    const std::string & style_in
)
```


### function MicrostructureSpecificationBase

```cpp
MicrostructureSpecificationBase(
    const std::string & type_in,
    const std::string & style_in,
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable type

```cpp
const std::string type;
```


### variable style

```cpp
const std::string style;
```


### variable tag

```cpp
const std::string tag;
```


### variable parser

```cpp
const std::unique_ptr< TextFileParser > parser;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000