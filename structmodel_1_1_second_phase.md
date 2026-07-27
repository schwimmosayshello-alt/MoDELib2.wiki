---
title: model::SecondPhase

---

# model::SecondPhase



 [More...](#detailed-description)


`#include <SecondPhase.h>`

Inherits from [model::StaticID< SecondPhase< dim > >](Classes/classmodel_1_1_static_i_d.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef const Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_second_phase.md#typedef-vectordim)**  |
| typedef std::map< size_t, std::shared_ptr< [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) > > | **[PlaneNormalContainerType](Classes/structmodel_1_1_second_phase.md#typedef-planenormalcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SecondPhase](Classes/structmodel_1_1_second_phase.md#function-secondphase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & _name, const std::map< const [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) *, std::shared_ptr< [GammaSurface](Classes/structmodel_1_1_gamma_surface.md) >> & _gsMap, const [PlaneNormalContainerType](Classes/structmodel_1_1_second_phase.md#typedef-planenormalcontainertype) & planes_in) |
| double | **[misfitEnergy](Classes/structmodel_1_1_second_phase.md#function-misfitenergy)**(const [VectorDim](Classes/structmodel_1_1_second_phase.md#typedef-vectordim) & s, const [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) *const gpb) const |
| double | **[misfitEnergy](Classes/structmodel_1_1_second_phase.md#function-misfitenergy)**(const [VectorDim](Classes/structmodel_1_1_second_phase.md#typedef-vectordim) & s, const size_t & planeID) const |
| std::shared_ptr< [GammaSurface](Classes/structmodel_1_1_gamma_surface.md) > | **[gammaSurface](Classes/structmodel_1_1_second_phase.md#function-gammasurface)**(const size_t & planeID) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[name](Classes/structmodel_1_1_second_phase.md#variable-name)**  |
| const std::map< const [GlidePlaneBase](Classes/structmodel_1_1_glide_plane_base.md) *, std::shared_ptr< [GammaSurface](Classes/structmodel_1_1_gamma_surface.md) > > | **[gsMap](Classes/structmodel_1_1_second_phase.md#variable-gsmap)**  |
| const [PlaneNormalContainerType](Classes/structmodel_1_1_second_phase.md#typedef-planenormalcontainertype) & | **[planes](Classes/structmodel_1_1_second_phase.md#variable-planes)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< SecondPhase< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< SecondPhase< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Detailed Description

```cpp
template <int dim>
struct model::SecondPhase;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef const Eigen::Matrix<double,dim,1> model::SecondPhase< dim >::VectorDim;
```


### typedef PlaneNormalContainerType

```cpp
typedef std::map<size_t,std::shared_ptr<GlidePlaneBase> > model::SecondPhase< dim >::PlaneNormalContainerType;
```


## Public Functions Documentation

### function SecondPhase

```cpp
SecondPhase(
    const std::string & _name,
    const std::map< const GlidePlaneBase *, std::shared_ptr< GammaSurface >> & _gsMap,
    const PlaneNormalContainerType & planes_in
)
```


### function misfitEnergy

```cpp
double misfitEnergy(
    const VectorDim & s,
    const GlidePlaneBase *const gpb
) const
```


### function misfitEnergy

```cpp
double misfitEnergy(
    const VectorDim & s,
    const size_t & planeID
) const
```


### function gammaSurface

```cpp
std::shared_ptr< GammaSurface > gammaSurface(
    const size_t & planeID
) const
```


## Public Attributes Documentation

### variable name

```cpp
const std::string name;
```


### variable gsMap

```cpp
const std::map< const GlidePlaneBase *, std::shared_ptr< GammaSurface > > gsMap;
```


### variable planes

```cpp
const PlaneNormalContainerType & planes;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000