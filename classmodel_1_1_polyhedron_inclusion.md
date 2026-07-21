---
title: model::PolyhedronInclusion

---

# model::PolyhedronInclusion



 [More...](#detailed-description)


`#include <PolyhedronInclusion.h>`

Inherits from [model::EshelbyInclusionBase< dim >](Classes/classmodel_1_1_eshelby_inclusion_base.md), std::map< size_t, Plane< dim > >, [model::EshelbyInclusionBase< dim >](Classes/classmodel_1_1_eshelby_inclusion_base.md), std::map< size_t, Plane< dim > >, [model::StaticID< EshelbyInclusionBase< dim > >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< size_t, VectorDim > > > | **[getFaces](Classes/classmodel_1_1_polyhedron_inclusion.md#function-getfaces)**(const std::map< size_t, [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim >> & nodesMap, const std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< size_t >> & faceIDs) |
| double | **[Phi_u_II_a](Classes/classmodel_1_1_polyhedron_inclusion.md#function-phi-u-ii-a)**(double a, double b, double le) |
| double | **[Phi_u_II_b](Classes/classmodel_1_1_polyhedron_inclusion.md#function-phi-u-ii-b)**(double a, double b, double le) |
| double | **[Phi_u_II_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-phi-u-ii-le)**(double a, double b, double le) |
| double | **[Psi_I1_a_a_a](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-a-a)**(double a, double b, double le) |
| double | **[Psi_I1_a_a_b](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-a-b)**(double a, double b, double le) |
| double | **[Psi_I1_a_a_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-a-le)**(double a, double b, double le) |
| double | **[Psi_I1_a_b_b](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-b-b)**(double a, double b, double le) |
| double | **[Psi_I1_a_b_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-b-le)**(double a, double b, double le) |
| double | **[Psi_I1_a_le_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-le-le)**(double a, double b, double le) |
| double | **[Psi_I1_b_b_b](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-b-b-b)**(double a, double b, double le) |
| double | **[Psi_I1_b_b_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-b-b-le)**(double a, double b, double le) |
| double | **[Psi_I1_b_le_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-b-le-le)**(double a, double b, double le) |
| double | **[Psi_I1_le_le_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-le-le-le)**(double a, double b, double le) |
| std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< size_t, VectorDim > > > | **[getFaces](Classes/classmodel_1_1_polyhedron_inclusion.md#function-getfaces)**(const std::map< size_t, [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim >> & nodesMap, const std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< size_t >> & faceIDs) |
| double | **[Phi_u_II_a](Classes/classmodel_1_1_polyhedron_inclusion.md#function-phi-u-ii-a)**(double a, double b, double le) |
| double | **[Phi_u_II_b](Classes/classmodel_1_1_polyhedron_inclusion.md#function-phi-u-ii-b)**(double a, double b, double le) |
| double | **[Phi_u_II_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-phi-u-ii-le)**(double a, double b, double le) |
| double | **[Psi_I1_a_a_a](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-a-a)**(double a, double b, double le) |
| double | **[Psi_I1_a_a_b](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-a-b)**(double a, double b, double le) |
| double | **[Psi_I1_a_a_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-a-le)**(double a, double b, double le) |
| double | **[Psi_I1_a_b_b](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-b-b)**(double a, double b, double le) |
| double | **[Psi_I1_a_b_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-b-le)**(double a, double b, double le) |
| double | **[Psi_I1_a_le_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-a-le-le)**(double a, double b, double le) |
| double | **[Psi_I1_b_b_b](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-b-b-b)**(double a, double b, double le) |
| double | **[Psi_I1_b_b_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-b-b-le)**(double a, double b, double le) |
| double | **[Psi_I1_b_le_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-b-le-le)**(double a, double b, double le) |
| double | **[Psi_I1_le_le_le](Classes/classmodel_1_1_polyhedron_inclusion.md#function-psi-i1-le-le-le)**(double a, double b, double le) |
| | **[PolyhedronInclusion](Classes/classmodel_1_1_polyhedron_inclusion.md#function-polyhedroninclusion)**(const std::map< size_t, [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim >> & nodesMap, const std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< size_t >> & faceIDs, const MatrixDim & _eT, const double & _nu, const double & _mu, const double & _mobilityReduction, const int & _phaseID, const std::shared_ptr< [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim >> & sph) |
| virtual bool | **[contains](Classes/classmodel_1_1_polyhedron_inclusion.md#function-contains)**(const VectorDim & x) const override |
| virtual MatrixDim | **[stress](Classes/classmodel_1_1_polyhedron_inclusion.md#function-stress)**(const VectorDim & x) const override |
| MatrixDim | **[elasticStrain](Classes/classmodel_1_1_polyhedron_inclusion.md#function-elasticstrain)**(const VectorDim & x) const |
| MatrixDim | **[strain](Classes/classmodel_1_1_polyhedron_inclusion.md#function-strain)**(const VectorDim & x) const |
| double | **[eshelbyTensorComponent](Classes/classmodel_1_1_polyhedron_inclusion.md#function-eshelbytensorcomponent)**(const int & i, const int & j, const int & k, const int & l, const MatrixDim & PHI, const MatrixDim & delta, const [Psi_I1](Classes/structmodel_1_1_psi___i1.md) & psi, const VectorDim & Svnorm, const VectorDim & Vnorm, const VectorDim & Vdir) const |
| MatrixVoigtSize | **[eshelbyTensorVoigt](Classes/classmodel_1_1_polyhedron_inclusion.md#function-eshelbytensorvoigt)**(const VectorDim & x) const |
| const std::map< size_t, [Plane](Classes/structmodel_1_1_plane.md)< dim > > & | **[planes](Classes/classmodel_1_1_polyhedron_inclusion.md#function-planes)**() const |
| | **[PolyhedronInclusion](Classes/classmodel_1_1_polyhedron_inclusion.md#function-polyhedroninclusion)**(const std::map< size_t, [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim >> & nodesMap, const std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< size_t >> & faceIDs, const MatrixDim & _eT, const double & _nu, const double & _mu, const double & _mobilityReduction, const int & _phaseID, const int & _masterID, const std::shared_ptr< [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim >> & sph) |
| virtual bool | **[contains](Classes/classmodel_1_1_polyhedron_inclusion.md#function-contains)**(const VectorDim & x) const override |
| virtual MatrixDim | **[stress](Classes/classmodel_1_1_polyhedron_inclusion.md#function-stress)**(const VectorDim & x) const override |
| MatrixDim | **[elasticStrain](Classes/classmodel_1_1_polyhedron_inclusion.md#function-elasticstrain)**(const VectorDim & x) const |
| MatrixDim | **[strain](Classes/classmodel_1_1_polyhedron_inclusion.md#function-strain)**(const VectorDim & x) const |
| double | **[eshelbyTensorComponent](Classes/classmodel_1_1_polyhedron_inclusion.md#function-eshelbytensorcomponent)**(const int & i, const int & j, const int & k, const int & l, const MatrixDim & PHI, const MatrixDim & delta, const [Psi_I1](Classes/structmodel_1_1_psi___i1.md) & psi, const VectorDim & Svnorm, const VectorDim & Vnorm, const VectorDim & Vdir) const |
| MatrixVoigtSize | **[eshelbyTensorVoigt](Classes/classmodel_1_1_polyhedron_inclusion.md#function-eshelbytensorvoigt)**(const VectorDim & x) const |
| const std::map< size_t, [Plane](Classes/structmodel_1_1_plane.md)< dim > > & | **[planes](Classes/classmodel_1_1_polyhedron_inclusion.md#function-planes)**() const |
| VectorDim | **[center](Classes/classmodel_1_1_polyhedron_inclusion.md#function-center)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [SymmetricVoigtTraits](Classes/structmodel_1_1_symmetric_voigt_traits.md)< dim > | **[voigtTraits](Classes/classmodel_1_1_polyhedron_inclusion.md#variable-voigttraits)**  |
| const MatrixDim | **[delta](Classes/classmodel_1_1_polyhedron_inclusion.md#variable-delta)**  |
| const std::map< size_t, [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim > > & | **[nodes](Classes/classmodel_1_1_polyhedron_inclusion.md#variable-nodes)**  |
| const std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< size_t, VectorDim > > > | **[faces](Classes/classmodel_1_1_polyhedron_inclusion.md#variable-faces)**  |
| const int | **[masterID](Classes/classmodel_1_1_polyhedron_inclusion.md#variable-masterid)**  |

## Additional inherited members

**Public Functions inherited from [model::EshelbyInclusionBase< dim >](Classes/classmodel_1_1_eshelby_inclusion_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[EshelbyInclusionBase](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-eshelbyinclusionbase)**(const MatrixDim & _eT, const double & _nu, const double & _mu, const double & _mobilityReduction, const int & _phaseID, const std::shared_ptr< [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim >> & sph) |
| virtual | **[~EshelbyInclusionBase](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-~eshelbyinclusionbase)**() |

**Public Attributes inherited from [model::EshelbyInclusionBase< dim >](Classes/classmodel_1_1_eshelby_inclusion_base.md)**

|                | Name           |
| -------------- | -------------- |
| const double | **[nu](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-nu)**  |
| const double | **[mu](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-mu)**  |
| const double | **[lambda](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-lambda)**  |
| const double | **[mobilityReduction](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-mobilityreduction)**  |
| const int | **[phaseID](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-phaseid)**  |
| const std::shared_ptr< [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim > > | **[secondPhase](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-secondphase)**  |
| MatrixDim | **[eT](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-et)**  |
| double | **[eTNorm](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-etnorm)**  |
| MatrixDim | **[pT](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-pt)**  |

**Public Functions inherited from [model::EshelbyInclusionBase< dim >](Classes/classmodel_1_1_eshelby_inclusion_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[EshelbyInclusionBase](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-eshelbyinclusionbase)**(const MatrixDim & _eT, const double & _nu, const double & _mu, const double & _mobilityReduction, const int & _phaseID, const std::shared_ptr< [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim >> & sph) |
| virtual | **[~EshelbyInclusionBase](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-~eshelbyinclusionbase)**() |

**Public Attributes inherited from [model::EshelbyInclusionBase< dim >](Classes/classmodel_1_1_eshelby_inclusion_base.md)**

|                | Name           |
| -------------- | -------------- |
| const double | **[nu](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-nu)**  |
| const double | **[mu](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-mu)**  |
| const double | **[lambda](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-lambda)**  |
| const double | **[mobilityReduction](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-mobilityreduction)**  |
| const int | **[phaseID](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-phaseid)**  |
| const std::shared_ptr< [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim > > | **[secondPhase](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-secondphase)**  |
| MatrixDim | **[eT](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-et)**  |
| double | **[eTNorm](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-etnorm)**  |
| MatrixDim | **[pT](Classes/classmodel_1_1_eshelby_inclusion_base.md#variable-pt)**  |

**Public Functions inherited from [model::StaticID< EshelbyInclusionBase< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< EshelbyInclusionBase< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Detailed Description

```cpp
template <int dim>
class model::PolyhedronInclusion;
```

## Public Functions Documentation

### function getFaces

```cpp
static std::map< size_t, std::vector< std::pair< size_t, VectorDim > > > getFaces(
    const std::map< size_t, PolyhedronInclusionNodeIO< dim >> & nodesMap,
    const std::map< size_t, std::vector< size_t >> & faceIDs
)
```


### function Phi_u_II_a

```cpp
static double Phi_u_II_a(
    double a,
    double b,
    double le
)
```


### function Phi_u_II_b

```cpp
static double Phi_u_II_b(
    double a,
    double b,
    double le
)
```


### function Phi_u_II_le

```cpp
static double Phi_u_II_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_a_a

```cpp
static double Psi_I1_a_a_a(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_a_b

```cpp
static double Psi_I1_a_a_b(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_a_le

```cpp
static double Psi_I1_a_a_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_b_b

```cpp
static double Psi_I1_a_b_b(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_b_le

```cpp
static double Psi_I1_a_b_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_le_le

```cpp
static double Psi_I1_a_le_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_b_b_b

```cpp
static double Psi_I1_b_b_b(
    double a,
    double b,
    double le
)
```


### function Psi_I1_b_b_le

```cpp
static double Psi_I1_b_b_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_b_le_le

```cpp
static double Psi_I1_b_le_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_le_le_le

```cpp
static double Psi_I1_le_le_le(
    double a,
    double b,
    double le
)
```


### function getFaces

```cpp
static std::map< size_t, std::vector< std::pair< size_t, VectorDim > > > getFaces(
    const std::map< size_t, PolyhedronInclusionNodeIO< dim >> & nodesMap,
    const std::map< size_t, std::vector< size_t >> & faceIDs
)
```


### function Phi_u_II_a

```cpp
static double Phi_u_II_a(
    double a,
    double b,
    double le
)
```


### function Phi_u_II_b

```cpp
static double Phi_u_II_b(
    double a,
    double b,
    double le
)
```


### function Phi_u_II_le

```cpp
static double Phi_u_II_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_a_a

```cpp
static double Psi_I1_a_a_a(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_a_b

```cpp
static double Psi_I1_a_a_b(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_a_le

```cpp
static double Psi_I1_a_a_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_b_b

```cpp
static double Psi_I1_a_b_b(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_b_le

```cpp
static double Psi_I1_a_b_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_a_le_le

```cpp
static double Psi_I1_a_le_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_b_b_b

```cpp
static double Psi_I1_b_b_b(
    double a,
    double b,
    double le
)
```


### function Psi_I1_b_b_le

```cpp
static double Psi_I1_b_b_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_b_le_le

```cpp
static double Psi_I1_b_le_le(
    double a,
    double b,
    double le
)
```


### function Psi_I1_le_le_le

```cpp
static double Psi_I1_le_le_le(
    double a,
    double b,
    double le
)
```


### function PolyhedronInclusion

```cpp
PolyhedronInclusion(
    const std::map< size_t, PolyhedronInclusionNodeIO< dim >> & nodesMap,
    const std::map< size_t, std::vector< size_t >> & faceIDs,
    const MatrixDim & _eT,
    const double & _nu,
    const double & _mu,
    const double & _mobilityReduction,
    const int & _phaseID,
    const std::shared_ptr< SecondPhase< dim >> & sph
)
```


### function contains

```cpp
virtual bool contains(
    const VectorDim & x
) const override
```


**Reimplements**: [model::EshelbyInclusionBase::contains](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-contains)


### function stress

```cpp
virtual MatrixDim stress(
    const VectorDim & x
) const override
```


**Reimplements**: [model::EshelbyInclusionBase::stress](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-stress)


### function elasticStrain

```cpp
MatrixDim elasticStrain(
    const VectorDim & x
) const
```


### function strain

```cpp
MatrixDim strain(
    const VectorDim & x
) const
```


### function eshelbyTensorComponent

```cpp
double eshelbyTensorComponent(
    const int & i,
    const int & j,
    const int & k,
    const int & l,
    const MatrixDim & PHI,
    const MatrixDim & delta,
    const Psi_I1 & psi,
    const VectorDim & Svnorm,
    const VectorDim & Vnorm,
    const VectorDim & Vdir
) const
```


### function eshelbyTensorVoigt

```cpp
MatrixVoigtSize eshelbyTensorVoigt(
    const VectorDim & x
) const
```


### function planes

```cpp
const std::map< size_t, Plane< dim > > & planes() const
```


### function PolyhedronInclusion

```cpp
PolyhedronInclusion(
    const std::map< size_t, PolyhedronInclusionNodeIO< dim >> & nodesMap,
    const std::map< size_t, std::vector< size_t >> & faceIDs,
    const MatrixDim & _eT,
    const double & _nu,
    const double & _mu,
    const double & _mobilityReduction,
    const int & _phaseID,
    const int & _masterID,
    const std::shared_ptr< SecondPhase< dim >> & sph
)
```


### function contains

```cpp
virtual bool contains(
    const VectorDim & x
) const override
```


**Reimplements**: [model::EshelbyInclusionBase::contains](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-contains)


### function stress

```cpp
virtual MatrixDim stress(
    const VectorDim & x
) const override
```


**Reimplements**: [model::EshelbyInclusionBase::stress](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-stress)


### function elasticStrain

```cpp
MatrixDim elasticStrain(
    const VectorDim & x
) const
```


### function strain

```cpp
MatrixDim strain(
    const VectorDim & x
) const
```


### function eshelbyTensorComponent

```cpp
double eshelbyTensorComponent(
    const int & i,
    const int & j,
    const int & k,
    const int & l,
    const MatrixDim & PHI,
    const MatrixDim & delta,
    const Psi_I1 & psi,
    const VectorDim & Svnorm,
    const VectorDim & Vnorm,
    const VectorDim & Vdir
) const
```


### function eshelbyTensorVoigt

```cpp
MatrixVoigtSize eshelbyTensorVoigt(
    const VectorDim & x
) const
```


### function planes

```cpp
const std::map< size_t, Plane< dim > > & planes() const
```


### function center

```cpp
VectorDim center() const
```


## Public Attributes Documentation

### variable voigtTraits

```cpp
static const SymmetricVoigtTraits< dim > voigtTraits =SymmetricVoigtTraits<dim>((typename SymmetricVoigtTraits<dim>::VoigtSizeMatrixType()<<0,0,1,1,2,2,1,2,0,2,0,1).finished());
```


### variable delta

```cpp
const MatrixDim delta;
```


### variable nodes

```cpp
const std::map< size_t, PolyhedronInclusionNodeIO< dim > > & nodes;
```


### variable faces

```cpp
const std::map< size_t, std::vector< std::pair< size_t, VectorDim > > > faces;
```


### variable masterID

```cpp
const int masterID;
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000