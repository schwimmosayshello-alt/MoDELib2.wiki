---

![Diagram](images/classmodel_1_1_eshelby_inclusion_base__inherit__graph.jpg)
title: model::EshelbyInclusionBase

---

# model::EshelbyInclusionBase



 [More...](#detailed-description)


`#include <EshelbyInclusionBase.h>`

Inherits from [model::StaticID< EshelbyInclusionBase< dim > >](classmodel_1_1_static_i_d)

Inherited by [model::PolyhedronInclusion< dim >](classmodel_1_1_polyhedron_inclusion), [model::PolyhedronInclusion< dim >](classmodel_1_1_polyhedron_inclusion), [model::SphericalInclusion< dim >](classmodel_1_1_spherical_inclusion)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[EshelbyInclusionBase](classmodel_1_1_eshelby_inclusion_base#function-eshelbyinclusionbase)**(const MatrixDim & _eT, const double & _nu, const double & _mu, const double & _mobilityReduction, const int & _phaseID, const std::shared_ptr< [SecondPhase](structmodel_1_1_second_phase)< dim >> & sph) |
| virtual | **[~EshelbyInclusionBase](classmodel_1_1_eshelby_inclusion_base#function-~eshelbyinclusionbase)**() |
| virtual bool | **[contains](classmodel_1_1_eshelby_inclusion_base#function-contains)**(const VectorDim & x) const =0 |
| virtual MatrixDim | **[stress](classmodel_1_1_eshelby_inclusion_base#function-stress)**(const VectorDim & x) const =0 |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[nu](classmodel_1_1_eshelby_inclusion_base#variable-nu)**  |
| const double | **[mu](classmodel_1_1_eshelby_inclusion_base#variable-mu)**  |
| const double | **[lambda](classmodel_1_1_eshelby_inclusion_base#variable-lambda)**  |
| const double | **[mobilityReduction](classmodel_1_1_eshelby_inclusion_base#variable-mobilityreduction)**  |
| const int | **[phaseID](classmodel_1_1_eshelby_inclusion_base#variable-phaseid)**  |
| const std::shared_ptr< [SecondPhase](structmodel_1_1_second_phase)< dim > > | **[secondPhase](classmodel_1_1_eshelby_inclusion_base#variable-secondphase)**  |
| MatrixDim | **[eT](classmodel_1_1_eshelby_inclusion_base#variable-et)**  |
| double | **[eTNorm](classmodel_1_1_eshelby_inclusion_base#variable-etnorm)**  |
| MatrixDim | **[pT](classmodel_1_1_eshelby_inclusion_base#variable-pt)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< EshelbyInclusionBase< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< EshelbyInclusionBase< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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


**Reimplemented by**: [model::PolyhedronInclusion::contains](classmodel_1_1_polyhedron_inclusion#function-contains), [model::PolyhedronInclusion::contains](classmodel_1_1_polyhedron_inclusion#function-contains), [model::SphericalInclusion::contains](classmodel_1_1_spherical_inclusion#function-contains)


### function stress

```cpp
virtual MatrixDim stress(
    const VectorDim & x
) const =0
```


**Reimplemented by**: [model::PolyhedronInclusion::stress](classmodel_1_1_polyhedron_inclusion#function-stress), [model::PolyhedronInclusion::stress](classmodel_1_1_polyhedron_inclusion#function-stress), [model::SphericalInclusion::stress](classmodel_1_1_spherical_inclusion#function-stress)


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

Updated on 2026-08-04 at 20:08:52 +0000
