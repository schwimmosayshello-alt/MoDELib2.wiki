---
title: model::LinearWeakAssembler< LinearWeakFormType, 1 >

---

# model::LinearWeakAssembler< LinearWeakFormType, 1 >



 [More...](#detailed-description)


`#include <LinearWeakAssembler.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LinearWeakAssembler](Classes/structmodel_1_1_linear_weak_assembler.md)< LinearWeakFormType, 1 > | **[LinearWeakAssemblerType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-linearweakassemblertype)**  |
| typedef LinearWeakFormType::LinearFormType | **[LinearFormType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-linearformtype)**  |
| typedef LinearWeakFormType::IntegrationDomainType | **[IntegrationDomainType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-integrationdomaintype)**  |
| typedef LinearFormType::TrialFunctionType | **[TrialFunctionType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [TrialFunctionType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-trialfunctiontype) >::[ElementType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, [dofPerElement](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#variable-dofperelement), 1 > | **[ElementVectorType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-elementvectortype)**  |
| typedef IntegrationDomainType::QuadratureType | **[QuadratureType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-quadraturetype)**  |
| typedef [QuadratureType::VectorDim](Files/py_mo_d_e_lib_8cxx.md#typedef-vectordim) | **[AbscissaType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-abscissatype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearWeakAssembler](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#function-linearweakassembler)**(const LinearWeakFormType & lwf_in) |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > | **[assemble](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#function-assemble)**() const |
| [ElementVectorType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-elementvectortype) | **[assemblyKernel](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#function-assemblykernel)**(const [AbscissaType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-abscissatype) & a1, const [ElementType](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#typedef-elementtype) & ele, const int & boundaryFace) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#variable-dim)**  |
| constexpr static int | **[dofPerNode](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#variable-dofperelement)**  |
| constexpr static int | **[evalCols](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#variable-evalcols)**  |
| const LinearWeakFormType & | **[lwf](Classes/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4.md#variable-lwf)**  |

## Detailed Description

```cpp
template <typename LinearWeakFormType >
struct model::LinearWeakAssembler< LinearWeakFormType, 1 >;
```

## Public Types Documentation

### typedef LinearWeakAssemblerType

```cpp
typedef LinearWeakAssembler<LinearWeakFormType,1> model::LinearWeakAssembler< LinearWeakFormType, 1 >::LinearWeakAssemblerType;
```


### typedef LinearFormType

```cpp
typedef LinearWeakFormType::LinearFormType model::LinearWeakAssembler< LinearWeakFormType, 1 >::LinearFormType;
```


### typedef IntegrationDomainType

```cpp
typedef LinearWeakFormType::IntegrationDomainType model::LinearWeakAssembler< LinearWeakFormType, 1 >::IntegrationDomainType;
```


### typedef TrialFunctionType

```cpp
typedef LinearFormType::TrialFunctionType model::LinearWeakAssembler< LinearWeakFormType, 1 >::TrialFunctionType;
```


### typedef ElementType

```cpp
typedef TypeTraits<TrialFunctionType>::ElementType model::LinearWeakAssembler< LinearWeakFormType, 1 >::ElementType;
```


### typedef ElementVectorType

```cpp
typedef Eigen::Matrix<double,dofPerElement,1> model::LinearWeakAssembler< LinearWeakFormType, 1 >::ElementVectorType;
```


### typedef QuadratureType

```cpp
typedef IntegrationDomainType::QuadratureType model::LinearWeakAssembler< LinearWeakFormType, 1 >::QuadratureType;
```


### typedef AbscissaType

```cpp
typedef QuadratureType::VectorDim model::LinearWeakAssembler< LinearWeakFormType, 1 >::AbscissaType;
```


## Public Functions Documentation

### function LinearWeakAssembler

```cpp
inline LinearWeakAssembler(
    const LinearWeakFormType & lwf_in
)
```


### function assemble

```cpp
inline Eigen::Matrix< double, Eigen::Dynamic, 1 > assemble() const
```


### function assemblyKernel

```cpp
inline ElementVectorType assemblyKernel(
    const AbscissaType & a1,
    const ElementType & ele,
    const int & boundaryFace
) const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =IntegrationDomainType::dim;
```


### variable dofPerNode

```cpp
static constexpr static int dofPerNode =TypeTraits<TrialFunctionType>::dofPerNode;
```


### variable dofPerElement

```cpp
static constexpr static int dofPerElement =TypeTraits<TrialFunctionType>::dofPerElement;
```


### variable evalCols

```cpp
static constexpr static int evalCols =LinearFormType::evalCols;
```


### variable lwf

```cpp
const LinearWeakFormType & lwf;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000