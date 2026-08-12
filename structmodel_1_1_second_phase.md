---

![Diagram](images/structmodel_1_1_second_phase__inherit__graph.jpg)
title: model::SecondPhase

---

# model::SecondPhase



 [More...](#detailed-description)


`#include <SecondPhase.h>`

Inherits from [model::StaticID< SecondPhase< dim > >](classmodel_1_1_static_i_d)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef const Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_second_phase#typedef-vectordim)**  |
| typedef std::map< size_t, std::shared_ptr< [GlidePlaneBase](structmodel_1_1_glide_plane_base) > > | **[PlaneNormalContainerType](structmodel_1_1_second_phase#typedef-planenormalcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SecondPhase](structmodel_1_1_second_phase#function-secondphase)**(const [std::string](triangle_8cpp#variable-string) & _name, const std::map< const [GlidePlaneBase](structmodel_1_1_glide_plane_base) *, std::shared_ptr< [GammaSurface](structmodel_1_1_gamma_surface) >> & _gsMap, const [PlaneNormalContainerType](structmodel_1_1_second_phase#typedef-planenormalcontainertype) & planes_in) |
| double | **[misfitEnergy](structmodel_1_1_second_phase#function-misfitenergy)**(const [VectorDim](structmodel_1_1_second_phase#typedef-vectordim) & s, const [GlidePlaneBase](structmodel_1_1_glide_plane_base) *const gpb) const |
| double | **[misfitEnergy](structmodel_1_1_second_phase#function-misfitenergy)**(const [VectorDim](structmodel_1_1_second_phase#typedef-vectordim) & s, const size_t & planeID) const |
| std::shared_ptr< [GammaSurface](structmodel_1_1_gamma_surface) > | **[gammaSurface](structmodel_1_1_second_phase#function-gammasurface)**(const size_t & planeID) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[name](structmodel_1_1_second_phase#variable-name)**  |
| const std::map< const [GlidePlaneBase](structmodel_1_1_glide_plane_base) *, std::shared_ptr< [GammaSurface](structmodel_1_1_gamma_surface) > > | **[gsMap](structmodel_1_1_second_phase#variable-gsmap)**  |
| const [PlaneNormalContainerType](structmodel_1_1_second_phase#typedef-planenormalcontainertype) & | **[planes](structmodel_1_1_second_phase#variable-planes)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< SecondPhase< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< SecondPhase< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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

Updated on 2026-08-12 at 15:50:55 +0000
