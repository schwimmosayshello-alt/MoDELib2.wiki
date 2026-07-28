---
title: model::SphericalInclusion

---

# model::SphericalInclusion



 [More...](#detailed-description)


`#include <SphericalInclusion.h>`

Inherits from [model::EshelbyInclusionBase< dim >](Classes/classmodel_1_1_eshelby_inclusion_base.md), [model::StaticID< EshelbyInclusionBase< dim > >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SphericalInclusion](Classes/classmodel_1_1_spherical_inclusion.md#function-sphericalinclusion)**(const VectorDim & _C, const double & _a, const MatrixDim & _eT, const double & _nu, const double & _mu, const double & _mobilityReduction, const int & _phaseID, const std::shared_ptr< [SecondPhase](Classes/structmodel_1_1_second_phase.md)< dim >> & sph) |
| virtual bool | **[contains](Classes/classmodel_1_1_spherical_inclusion.md#function-contains)**(const VectorDim & x) const override |
| virtual MatrixDim | **[stress](Classes/classmodel_1_1_spherical_inclusion.md#function-stress)**(const VectorDim & x) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[L](Classes/classmodel_1_1_spherical_inclusion.md#variable-l)**  |
| const double | **[M](Classes/classmodel_1_1_spherical_inclusion.md#variable-m)**  |
| VectorDim | **[C](Classes/classmodel_1_1_spherical_inclusion.md#variable-c)**  |
| double | **[a](Classes/classmodel_1_1_spherical_inclusion.md#variable-a)**  |
| double | **[a2](Classes/classmodel_1_1_spherical_inclusion.md#variable-a2)**  |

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
class model::SphericalInclusion;
```

## Public Functions Documentation

### function SphericalInclusion

```cpp
SphericalInclusion(
    const VectorDim & _C,
    const double & _a,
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


## Public Attributes Documentation

### variable L

```cpp
const double L;
```


### variable M

```cpp
const double M;
```


### variable C

```cpp
VectorDim C;
```


### variable a

```cpp
double a;
```


### variable a2

```cpp
double a2;
```


-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000