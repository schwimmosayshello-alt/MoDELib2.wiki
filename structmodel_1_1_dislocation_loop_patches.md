---
title: model::DislocationLoopPatches

---

# model::DislocationLoopPatches



 [More...](#detailed-description)


`#include <DislocationLoopPatches.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-vectordim)**  |
| typedef [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim > | **[PeriodicGlidePlaneType](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-periodicglideplanetype)**  |
| typedef std::map< std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > >, [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorLowerDim](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-vectorlowerdim) > > | **[LocalPatchPositionType](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-localpatchpositiontype)**  |
| typedef std::map< std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > >, [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-vectordim) > > | **[GlobalPatchPositionType](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-globalpatchpositiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationLoopPatches](Classes/structmodel_1_1_dislocation_loop_patches.md#function-dislocationlooppatches)**(const std::shared_ptr< [PeriodicGlidePlaneType](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-periodicglideplanetype) > & periodicGlidePlane_in) |
| void | **[update](Classes/structmodel_1_1_dislocation_loop_patches.md#function-update)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-vectordim) > & linkShifts, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-vectordim) > & nodePos) |
| const [LocalPatchPositionType](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-localpatchpositiontype) & | **[localPatches](Classes/structmodel_1_1_dislocation_loop_patches.md#function-localpatches)**() const |
| const [GlobalPatchPositionType](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-globalpatchpositiontype) & | **[globalPatches](Classes/structmodel_1_1_dislocation_loop_patches.md#function-globalpatches)**() const |
| [LocalPatchPositionType](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-localpatchpositiontype) & | **[localPatches](Classes/structmodel_1_1_dislocation_loop_patches.md#function-localpatches)**() |
| [GlobalPatchPositionType](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-globalpatchpositiontype) & | **[globalPatches](Classes/structmodel_1_1_dislocation_loop_patches.md#function-globalpatches)**() |
| const [VectorDim](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-vectordim) | **[orientedArea](Classes/structmodel_1_1_dislocation_loop_patches.md#function-orientedarea)**() const |
| double | **[solidAngle](Classes/structmodel_1_1_dislocation_loop_patches.md#function-solidangle)**(const [VectorDim](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-vectordim) & x) const |
| int | **[windingNumber](Classes/structmodel_1_1_dislocation_loop_patches.md#function-windingnumber)**(const [VectorDim](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-vectordim) & pt) const |
| int | **[windingNumber](Classes/structmodel_1_1_dislocation_loop_patches.md#function-windingnumber)**(const Eigen::Matrix< double, dim-1, 1 > & localPt, const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim >> & ptPlane) const |
| template <typename T \> <br>int | **[sgn](Classes/structmodel_1_1_dislocation_loop_patches.md#function-sgn)**(const T & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [PeriodicGlidePlaneType](Classes/structmodel_1_1_dislocation_loop_patches.md#typedef-periodicglideplanetype) > | **[periodicGlidePlane](Classes/structmodel_1_1_dislocation_loop_patches.md#variable-periodicglideplane)**  |

## Detailed Description

```cpp
template <int dim>
struct model::DislocationLoopPatches;
```

## Public Types Documentation

### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::DislocationLoopPatches< dim >::VectorLowerDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DislocationLoopPatches< dim >::VectorDim;
```


### typedef PeriodicGlidePlaneType

```cpp
typedef PeriodicGlidePlane<dim> model::DislocationLoopPatches< dim >::PeriodicGlidePlaneType;
```


### typedef LocalPatchPositionType

```cpp
typedef std::map<std::shared_ptr<PeriodicPlanePatch<dim> >,std::vector<VectorLowerDim> > model::DislocationLoopPatches< dim >::LocalPatchPositionType;
```


### typedef GlobalPatchPositionType

```cpp
typedef std::map<std::shared_ptr<PeriodicPlanePatch<dim> >,std::vector<VectorDim> > model::DislocationLoopPatches< dim >::GlobalPatchPositionType;
```


## Public Functions Documentation

### function DislocationLoopPatches

```cpp
DislocationLoopPatches(
    const std::shared_ptr< PeriodicGlidePlaneType > & periodicGlidePlane_in
)
```


### function update

```cpp
void update(
    const std::vector< VectorDim > & linkShifts,
    const std::vector< VectorDim > & nodePos
)
```


### function localPatches

```cpp
const LocalPatchPositionType & localPatches() const
```


### function globalPatches

```cpp
const GlobalPatchPositionType & globalPatches() const
```


### function localPatches

```cpp
LocalPatchPositionType & localPatches()
```


### function globalPatches

```cpp
GlobalPatchPositionType & globalPatches()
```


### function orientedArea

```cpp
const VectorDim orientedArea() const
```


### function solidAngle

```cpp
double solidAngle(
    const VectorDim & x
) const
```


### function windingNumber

```cpp
int windingNumber(
    const VectorDim & pt
) const
```


ptsvectorof positions about which to compute the winding number of this loop


### function windingNumber

```cpp
int windingNumber(
    const Eigen::Matrix< double, dim-1, 1 > & localPt,
    const std::shared_ptr< GlidePlane< dim >> & ptPlane
) const
```


ptsvectorof positions about which to compute the winding number of this loop


### function sgn

```cpp
template <typename T >
static int sgn(
    const T & val
)
```


## Public Attributes Documentation

### variable periodicGlidePlane

```cpp
const std::shared_ptr< PeriodicGlidePlaneType > periodicGlidePlane;
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000