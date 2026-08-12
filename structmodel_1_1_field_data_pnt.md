---

![Diagram](images/structmodel_1_1_field_data_pnt__coll__graph.jpg)
title: model::FieldDataPnt

---

# model::FieldDataPnt






`#include <DDFieldWidget.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< 3 >::[ElementType](structmodel_1_1_field_data_pnt#typedef-elementtype) | **[ElementType](structmodel_1_1_field_data_pnt#typedef-elementtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FieldDataPnt](structmodel_1_1_field_data_pnt#function-fielddatapnt)**(const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & defectiveCrystal, const Eigen::Matrix< double, 3, 1 > & Pin, const [ElementType](structmodel_1_1_field_data_pnt#typedef-elementtype) *const ele_in) |
| double | **[value](structmodel_1_1_field_data_pnt#function-value)**(const int & valID, const [std::vector](infinite_displacement_8m#function-vector)< QCheckBox * > & microstructuresCheck) const |
| void | **[compute](structmodel_1_1_field_data_pnt#function-compute)**(const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & defectiveCrystal) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](structmodel_1_1_field_data_pnt#variable-msize)**  |
| constexpr int | **[iSize](structmodel_1_1_field_data_pnt#variable-isize)**  |
| const [SymmetricVoigtTraits](structmodel_1_1_symmetric_voigt_traits)< 3 > & | **[voigtTraits](structmodel_1_1_field_data_pnt#variable-voigttraits)**  |
| const Eigen::Matrix< double, 3, 1 > | **[P](structmodel_1_1_field_data_pnt#variable-p)**  |
| const [ElementType](structmodel_1_1_field_data_pnt#typedef-elementtype) *const | **[ele](structmodel_1_1_field_data_pnt#variable-ele)**  |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, 3, 1 > > | **[displacement](structmodel_1_1_field_data_pnt#variable-displacement)**  |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, 3, 3 > > | **[stress](structmodel_1_1_field_data_pnt#variable-stress)**  |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< 3 >::[mSize](structmodel_1_1_field_data_pnt#variable-msize), 1 > > | **[mobileConcentration](structmodel_1_1_field_data_pnt#variable-mobileconcentration)**  |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< 3 >::[iSize](structmodel_1_1_field_data_pnt#variable-isize), 1 > > | **[immobileClusters](structmodel_1_1_field_data_pnt#variable-immobileclusters)**  |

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

Updated on 2026-08-12 at 15:55:21 +0000
