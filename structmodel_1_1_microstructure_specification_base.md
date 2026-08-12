---

![Diagram](images/structmodel_1_1_microstructure_specification_base__inherit__graph.jpg)
title: model::MicrostructureSpecificationBase

---

# model::MicrostructureSpecificationBase






`#include <MicrostructureSpecificationBase.h>`

Inherits from [model::StaticID< MicrostructureSpecificationBase >](classmodel_1_1_static_i_d)

Inherited by [model::CircularCrackIndividualSpecification](structmodel_1_1_circular_crack_individual_specification), [model::CrackMeshIndividualSpecification](structmodel_1_1_crack_mesh_individual_specification), [model::FrankLoopsDensitySpecification](structmodel_1_1_frank_loops_density_specification), [model::FrankLoopsIndividualSpecification](structmodel_1_1_frank_loops_individual_specification), [model::PeriodicDipoleDensitySpecification](structmodel_1_1_periodic_dipole_density_specification), [model::PeriodicDipoleIndividualSpecification](structmodel_1_1_periodic_dipole_individual_specification), [model::PlanarLoopIndividualSpecification](structmodel_1_1_planar_loop_individual_specification), [model::PolyhedronInclusionIndividualSpecification](structmodel_1_1_polyhedron_inclusion_individual_specification), [model::PrismaticLoopDensitySpecification](structmodel_1_1_prismatic_loop_density_specification), [model::PrismaticLoopIndividualSpecification](structmodel_1_1_prismatic_loop_individual_specification), [model::ShearLoopDensitySpecification](structmodel_1_1_shear_loop_density_specification), [model::ShearLoopIndividualSpecification](structmodel_1_1_shear_loop_individual_specification), [model::SphericalInclusionDensitySpecification](structmodel_1_1_spherical_inclusion_density_specification), [model::SphericalInclusionIndividualSpecification](structmodel_1_1_spherical_inclusion_individual_specification), [model::StackingFaultTetrahedraDensitySpecification](structmodel_1_1_stacking_fault_tetrahedra_density_specification), [model::StackingFaultTetrahedraIndividualSpecification](structmodel_1_1_stacking_fault_tetrahedra_individual_specification)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base#function-microstructurespecificationbase)**(const [std::string](triangle_8cpp#variable-string) & type_in, const [std::string](triangle_8cpp#variable-string) & style_in) |
| | **[MicrostructureSpecificationBase](structmodel_1_1_microstructure_specification_base#function-microstructurespecificationbase)**(const [std::string](triangle_8cpp#variable-string) & type_in, const [std::string](triangle_8cpp#variable-string) & style_in, const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[type](structmodel_1_1_microstructure_specification_base#variable-type)**  |
| const [std::string](triangle_8cpp#variable-string) | **[style](structmodel_1_1_microstructure_specification_base#variable-style)**  |
| const [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_microstructure_specification_base#variable-tag)**  |
| const std::unique_ptr< [TextFileParser](classmodel_1_1_text_file_parser) > | **[parser](structmodel_1_1_microstructure_specification_base#variable-parser)**  |

## Additional inherited members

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

Updated on 2026-08-12 at 16:21:11 +0000
