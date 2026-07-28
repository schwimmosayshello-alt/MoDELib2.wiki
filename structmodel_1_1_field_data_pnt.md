---
title: model::FieldDataPnt

---

# model::FieldDataPnt






`#include <DDFieldWidget.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< 3 >::[ElementType](Classes/structmodel_1_1_field_data_pnt.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_field_data_pnt.md#typedef-elementtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FieldDataPnt](Classes/structmodel_1_1_field_data_pnt.md#function-fielddatapnt)**(const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & defectiveCrystal, const Eigen::Matrix< double, 3, 1 > & Pin, const [ElementType](Classes/structmodel_1_1_field_data_pnt.md#typedef-elementtype) *const ele_in) |
| double | **[value](Classes/structmodel_1_1_field_data_pnt.md#function-value)**(const int & valID, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< QCheckBox * > & microstructuresCheck) const |
| void | **[compute](Classes/structmodel_1_1_field_data_pnt.md#function-compute)**(const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & defectiveCrystal) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](Classes/structmodel_1_1_field_data_pnt.md#variable-msize)**  |
| constexpr int | **[iSize](Classes/structmodel_1_1_field_data_pnt.md#variable-isize)**  |
| const [SymmetricVoigtTraits](Classes/structmodel_1_1_symmetric_voigt_traits.md)< 3 > & | **[voigtTraits](Classes/structmodel_1_1_field_data_pnt.md#variable-voigttraits)**  |
| const Eigen::Matrix< double, 3, 1 > | **[P](Classes/structmodel_1_1_field_data_pnt.md#variable-p)**  |
| const [ElementType](Classes/structmodel_1_1_field_data_pnt.md#typedef-elementtype) *const | **[ele](Classes/structmodel_1_1_field_data_pnt.md#variable-ele)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, 3, 1 > > | **[displacement](Classes/structmodel_1_1_field_data_pnt.md#variable-displacement)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, 3, 3 > > | **[stress](Classes/structmodel_1_1_field_data_pnt.md#variable-stress)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< 3 >::[mSize](Classes/structmodel_1_1_field_data_pnt.md#variable-msize), 1 > > | **[mobileConcentration](Classes/structmodel_1_1_field_data_pnt.md#variable-mobileconcentration)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< 3 >::[iSize](Classes/structmodel_1_1_field_data_pnt.md#variable-isize), 1 > > | **[immobileClusters](Classes/structmodel_1_1_field_data_pnt.md#variable-immobileclusters)**  |

## Public Types Documentation

### typedef ElementType

```cpp
typedef MicrostructureBase<3>::ElementType model::FieldDataPnt::ElementType;
```


## Public Functions Documentation

### function FieldDataPnt

```cpp
FieldDataPnt(
    const DefectiveCrystal< 3 > & defectiveCrystal,
    const Eigen::Matrix< double, 3, 1 > & Pin,
    const ElementType *const ele_in
)
```


### function value

```cpp
double value(
    const int & valID,
    const std::vector< QCheckBox * > & microstructuresCheck
) const
```


### function compute

```cpp
void compute(
    const DefectiveCrystal< 3 > & defectiveCrystal
)
```


## Public Attributes Documentation

### variable mSize

```cpp
static constexpr int mSize =ClusterDynamicsParameters<3>::mSize;
```


### variable iSize

```cpp
static constexpr int iSize =ClusterDynamicsParameters<3>::iSize;
```


### variable voigtTraits

```cpp
const SymmetricVoigtTraits< 3 > & voigtTraits;
```


### variable P

```cpp
const Eigen::Matrix< double, 3, 1 > P;
```


### variable ele

```cpp
const ElementType *const ele;
```


### variable displacement

```cpp
std::vector< Eigen::Matrix< double, 3, 1 > > displacement;
```


### variable stress

```cpp
std::vector< Eigen::Matrix< double, 3, 3 > > stress;
```


### variable mobileConcentration

```cpp
std::vector< Eigen::Matrix< double, ClusterDynamicsParameters< 3 >::mSize, 1 > > mobileConcentration;
```


### variable immobileClusters

```cpp
std::vector< Eigen::Matrix< double, ClusterDynamicsParameters< 3 >::iSize, 1 > > immobileClusters;
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000