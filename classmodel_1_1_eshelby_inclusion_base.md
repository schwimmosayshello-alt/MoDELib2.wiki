---
title: model::EshelbyInclusionBase

---

# model::EshelbyInclusionBase



 [More...](#detailed-description)


`#include <EshelbyInclusionBase.h>`

Inherits from [model::StaticID< EshelbyInclusionBase< dim > >](Classes/classmodel_1_1_static_i_d.md)

Inherited by [model::PolyhedronInclusion< dim >](Classes/classmodel_1_1_polyhedron_inclusion.md), [model::PolyhedronInclusion< dim >](Classes/classmodel_1_1_polyhedron_inclusion.md), [model::SphericalInclusion< dim >](Classes/classmodel_1_1_spherical_inclusion.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[EshelbyInclusionBase](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-eshelbyinclusionbase)**(const MatrixDim & _eT, const double & _nu, const double & _mu, const double & _mobilityReduction, const int & _phaseID, const std::shared_ptr< [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim >> & sph) |
| virtual | **[~EshelbyInclusionBase](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-~eshelbyinclusionbase)**() |
| virtual bool | **[contains](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-contains)**(const VectorDim & x) const =0 |
| virtual MatrixDim | **[stress](Classes/classmodel_1_1_eshelby_inclusion_base.md#function-stress)**(const VectorDim & x) const =0 |

## Public Attributes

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

## Additional inherited members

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
class model::EshelbyInclusionBase;
```

## Public Functions Documentation

### function EshelbyInclusionBase

```cpp
EshelbyInclusionBase(
    const MatrixDim & _eT,
    const double & _nu,
    const double & _mu,
    const double & _mobilityReduction,
    const int & _phaseID,
    const std::shared_ptr< SecondPhase< dim >> & sph
)
```


### function ~EshelbyInclusionBase

```cpp
virtual ~EshelbyInclusionBase()
```


### function contains

```cpp
virtual bool contains(
    const VectorDim & x
) const =0
```


**Reimplemented by**: [model::PolyhedronInclusion::contains](Classes/classmodel_1_1_polyhedron_inclusion.md#function-contains), [model::PolyhedronInclusion::contains](Classes/classmodel_1_1_polyhedron_inclusion.md#function-contains), [model::SphericalInclusion::contains](Classes/classmodel_1_1_spherical_inclusion.md#function-contains)


### function stress

```cpp
virtual MatrixDim stress(
    const VectorDim & x
) const =0
```


**Reimplemented by**: [model::PolyhedronInclusion::stress](Classes/classmodel_1_1_polyhedron_inclusion.md#function-stress), [model::PolyhedronInclusion::stress](Classes/classmodel_1_1_polyhedron_inclusion.md#function-stress), [model::SphericalInclusion::stress](Classes/classmodel_1_1_spherical_inclusion.md#function-stress)


## Public Attributes Documentation

### variable nu

```cpp
const double nu;
```


### variable mu

```cpp
const double mu;
```


### variable lambda

```cpp
const double lambda;
```


### variable mobilityReduction

```cpp
const double mobilityReduction;
```


### variable phaseID

```cpp
const int phaseID;
```


### variable secondPhase

```cpp
const std::shared_ptr< SecondPhase< dim > > secondPhase;
```


### variable eT

```cpp
MatrixDim eT;
```


### variable eTNorm

```cpp
double eTNorm;
```


### variable pT

```cpp
MatrixDim pT;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000