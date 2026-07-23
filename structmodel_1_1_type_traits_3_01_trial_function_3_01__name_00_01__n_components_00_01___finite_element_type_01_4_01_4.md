---
title: model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >

---

# model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >



 [More...](#detailed-description)


`#include <TrialFunctionTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _FiniteElementType | **[FiniteElementType](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#typedef-finiteelementtype)**  |
| typedef FiniteElementType::ElementType | **[ElementType](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#typedef-elementtype)**  |
| typedef FiniteElementType::NodeType | **[NodeType](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#typedef-nodetype)**  |
| typedef FiniteElementType::NodeContainerType | **[NodeContainerType](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#typedef-nodecontainertype)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dim)+1, 1 > | **[BaryType](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [nComponents](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-ncomponents), [dofPerElement](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dofperelement) > | **[ShapeFunctionMatrixType](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#typedef-shapefunctionmatrixtype)**  |
| typedef Eigen::Matrix< double, [nComponents](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-ncomponents) *[dim](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dim), [dofPerElement](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dofperelement) > | **[ShapeFunctionGradMatrixType](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#typedef-shapefunctiongradmatrixtype)**  |
| typedef Eigen::Matrix< double,([dim](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dim) *([dim](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dim)+1))/2, [dofPerElement](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dofperelement) > | **[ShapeFunctionDefMatrixType](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#typedef-shapefunctiondefmatrixtype)**  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[nodesPerElement](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-nodesperelement)**  |
| constexpr static int | **[nComponents](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-ncomponents)**  |
| constexpr static int | **[dim](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dim)**  |
| constexpr static int | **[dofPerNode](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md#variable-dofperelement)**  |

## Detailed Description

```cpp
template <char _name,
int _nComponents,
typename _FiniteElementType >
struct model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >;
```


NOTE: if dofPerElement is too large, you may get the [Eigen](Namespaces/namespace_eigen.md) error OBJECT_ALLOCATED_ON_STACK_IS_TOO_BIG #define EIGEN_STACK_ALLOCATION_LIMIT 1000000 

## Public Types Documentation

### typedef FiniteElementType

```cpp
typedef _FiniteElementType model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >::FiniteElementType;
```


### typedef ElementType

```cpp
typedef FiniteElementType::ElementType model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >::ElementType;
```


### typedef NodeType

```cpp
typedef FiniteElementType::NodeType model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >::NodeType;
```


### typedef NodeContainerType

```cpp
typedef FiniteElementType::NodeContainerType model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >::NodeContainerType;
```


### typedef BaryType

```cpp
typedef Eigen::Matrix<double,dim+1,1> model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >::BaryType;
```


### typedef ShapeFunctionMatrixType

```cpp
typedef Eigen::Matrix<double,nComponents,dofPerElement> model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >::ShapeFunctionMatrixType;
```


### typedef ShapeFunctionGradMatrixType

```cpp
typedef Eigen::Matrix<double,nComponents*dim,dofPerElement> model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >::ShapeFunctionGradMatrixType;
```


### typedef ShapeFunctionDefMatrixType

```cpp
typedef Eigen::Matrix<double,(dim*(dim+1))/2,dofPerElement> model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >::ShapeFunctionDefMatrixType;
```


## Public Attributes Documentation

### variable nodesPerElement

```cpp
static constexpr static int nodesPerElement =ElementType::nodesPerElement;
```


### variable nComponents

```cpp
static constexpr static int nComponents =_nComponents;
```


### variable dim

```cpp
static constexpr static int dim =FiniteElementType::dim;
```


### variable dofPerNode

```cpp
static constexpr static int dofPerNode =ElementType::dofPerNode(nComponents);
```


### variable dofPerElement

```cpp
static constexpr static int dofPerElement =dofPerNode*nodesPerElement;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000