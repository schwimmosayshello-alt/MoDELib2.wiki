---

![Diagram](images/structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4__coll__graph.jpg)
title: model::LinearWeakAssembler< LinearWeakFormType, 1 >

---

# model::LinearWeakAssembler< LinearWeakFormType, 1 >



 [More...](#detailed-description)


`#include <LinearWeakAssembler.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LinearWeakAssembler](structmodel_1_1_linear_weak_assembler)< LinearWeakFormType, 1 > | **[LinearWeakAssemblerType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-linearweakassemblertype)**  |
| typedef LinearWeakFormType::LinearFormType | **[LinearFormType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-linearformtype)**  |
| typedef LinearWeakFormType::IntegrationDomainType | **[IntegrationDomainType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-integrationdomaintype)**  |
| typedef LinearFormType::TrialFunctionType | **[TrialFunctionType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-trialfunctiontype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [TrialFunctionType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-trialfunctiontype) >::[ElementType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-elementtype) | **[ElementType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, [dofPerElement](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#variable-dofperelement), 1 > | **[ElementVectorType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-elementvectortype)**  |
| typedef IntegrationDomainType::QuadratureType | **[QuadratureType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-quadraturetype)**  |
| typedef [QuadratureType::VectorDim](py_mo_d_e_lib_8cxx#typedef-vectordim) | **[AbscissaType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-abscissatype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearWeakAssembler](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#function-linearweakassembler)**(const LinearWeakFormType & lwf_in) |
| Eigen::Matrix< double, Eigen::Dynamic, 1 > | **[assemble](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#function-assemble)**() const |
| [ElementVectorType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-elementvectortype) | **[assemblyKernel](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#function-assemblykernel)**(const [AbscissaType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-abscissatype) & a1, const [ElementType](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#typedef-elementtype) & ele, const int & boundaryFace) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#variable-dim)**  |
| constexpr static int | **[dofPerNode](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#variable-dofperelement)**  |
| constexpr static int | **[evalCols](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#variable-evalcols)**  |
| const LinearWeakFormType & | **[lwf](structmodel_1_1_linear_weak_assembler_3_01_linear_weak_form_type_00_011_01_4#variable-lwf)**  |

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

Updated on 2026-07-29 at 15:47:13 +0000
