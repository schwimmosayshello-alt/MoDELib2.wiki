---

![Diagram](images/classmodel_1_1_spherical_inclusion__inherit__graph.jpg)
title: model::SphericalInclusion

---

# model::SphericalInclusion



 [More...](#detailed-description)


`#include <SphericalInclusion.h>`

Inherits from [model::EshelbyInclusionBase< dim >](classmodel_1_1_eshelby_inclusion_base), [model::StaticID< EshelbyInclusionBase< dim > >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SphericalInclusion](classmodel_1_1_spherical_inclusion#function-sphericalinclusion)**(const VectorDim & _C, const double & _a, const MatrixDim & _eT, const double & _nu, const double & _mu, const double & _mobilityReduction, const int & _phaseID, const std::shared_ptr< [SecondPhase](structmodel_1_1_second_phase)< dim >> & sph) |
| virtual bool | **[contains](classmodel_1_1_spherical_inclusion#function-contains)**(const VectorDim & x) const override |
| virtual MatrixDim | **[stress](classmodel_1_1_spherical_inclusion#function-stress)**(const VectorDim & x) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[L](classmodel_1_1_spherical_inclusion#variable-l)**  |
| const double | **[M](classmodel_1_1_spherical_inclusion#variable-m)**  |
| VectorDim | **[C](classmodel_1_1_spherical_inclusion#variable-c)**  |
| double | **[a](classmodel_1_1_spherical_inclusion#variable-a)**  |
| double | **[a2](classmodel_1_1_spherical_inclusion#variable-a2)**  |

## Additional inherited members

**Public Functions inherited from [model::EshelbyInclusionBase< dim >](classmodel_1_1_eshelby_inclusion_base)**

|                | Name           |
| -------------- | -------------- |
| | **[EshelbyInclusionBase](classmodel_1_1_eshelby_inclusion_base#function-eshelbyinclusionbase)**(const MatrixDim & _eT, const double & _nu, const double & _mu, const double & _mobilityReduction, const int & _phaseID, const std::shared_ptr< [SecondPhase](structmodel_1_1_second_phase)< dim >> & sph) |
| virtual | **[~EshelbyInclusionBase](classmodel_1_1_eshelby_inclusion_base#function-~eshelbyinclusionbase)**() |

**Public Attributes inherited from [model::EshelbyInclusionBase< dim >](classmodel_1_1_eshelby_inclusion_base)**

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


**Reimplements**: [model::EshelbyInclusionBase::contains](classmodel_1_1_eshelby_inclusion_base#function-contains)


### function stress

```cpp
virtual MatrixDim stress(
    const VectorDim & x
) const override
```


**Reimplements**: [model::EshelbyInclusionBase::stress](classmodel_1_1_eshelby_inclusion_base#function-stress)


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

Updated on 2026-08-12 at 16:23:39 +0000
