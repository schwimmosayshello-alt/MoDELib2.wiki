---

![Diagram](images/structmodel_1_1_dislocation_loop_patches__coll__graph.jpg)
title: model::DislocationLoopPatches

---

# model::DislocationLoopPatches



 [More...](#detailed-description)


`#include <DislocationLoopPatches.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_dislocation_loop_patches#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_dislocation_loop_patches#typedef-vectordim)**  |
| typedef [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim > | **[PeriodicGlidePlaneType](structmodel_1_1_dislocation_loop_patches#typedef-periodicglideplanetype)**  |
| typedef std::map< std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > >, [std::vector](infinite_displacement_8m#function-vector)< [VectorLowerDim](structmodel_1_1_dislocation_loop_patches#typedef-vectorlowerdim) > > | **[LocalPatchPositionType](structmodel_1_1_dislocation_loop_patches#typedef-localpatchpositiontype)**  |
| typedef std::map< std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > >, [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_dislocation_loop_patches#typedef-vectordim) > > | **[GlobalPatchPositionType](structmodel_1_1_dislocation_loop_patches#typedef-globalpatchpositiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationLoopPatches](structmodel_1_1_dislocation_loop_patches#function-dislocationlooppatches)**(const std::shared_ptr< [PeriodicGlidePlaneType](structmodel_1_1_dislocation_loop_patches#typedef-periodicglideplanetype) > & periodicGlidePlane_in) |
| void | **[update](structmodel_1_1_dislocation_loop_patches#function-update)**(const [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_dislocation_loop_patches#typedef-vectordim) > & linkShifts, const [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_dislocation_loop_patches#typedef-vectordim) > & nodePos) |
| const [LocalPatchPositionType](structmodel_1_1_dislocation_loop_patches#typedef-localpatchpositiontype) & | **[localPatches](structmodel_1_1_dislocation_loop_patches#function-localpatches)**() const |
| const [GlobalPatchPositionType](structmodel_1_1_dislocation_loop_patches#typedef-globalpatchpositiontype) & | **[globalPatches](structmodel_1_1_dislocation_loop_patches#function-globalpatches)**() const |
| [LocalPatchPositionType](structmodel_1_1_dislocation_loop_patches#typedef-localpatchpositiontype) & | **[localPatches](structmodel_1_1_dislocation_loop_patches#function-localpatches)**() |
| [GlobalPatchPositionType](structmodel_1_1_dislocation_loop_patches#typedef-globalpatchpositiontype) & | **[globalPatches](structmodel_1_1_dislocation_loop_patches#function-globalpatches)**() |
| const [VectorDim](structmodel_1_1_dislocation_loop_patches#typedef-vectordim) | **[orientedArea](structmodel_1_1_dislocation_loop_patches#function-orientedarea)**() const |
| double | **[solidAngle](structmodel_1_1_dislocation_loop_patches#function-solidangle)**(const [VectorDim](structmodel_1_1_dislocation_loop_patches#typedef-vectordim) & x) const |
| int | **[windingNumber](structmodel_1_1_dislocation_loop_patches#function-windingnumber)**(const [VectorDim](structmodel_1_1_dislocation_loop_patches#typedef-vectordim) & pt) const |
| int | **[windingNumber](structmodel_1_1_dislocation_loop_patches#function-windingnumber)**(const Eigen::Matrix< double, dim-1, 1 > & localPt, const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim >> & ptPlane) const |
| template <typename T \> <br>int | **[sgn](structmodel_1_1_dislocation_loop_patches#function-sgn)**(const T & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [PeriodicGlidePlaneType](structmodel_1_1_dislocation_loop_patches#typedef-periodicglideplanetype) > | **[periodicGlidePlane](structmodel_1_1_dislocation_loop_patches#variable-periodicglideplane)**  |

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

Updated on 2026-08-04 at 20:08:52 +0000
