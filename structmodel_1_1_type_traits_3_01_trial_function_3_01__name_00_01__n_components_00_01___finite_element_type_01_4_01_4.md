---
title: model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >

---

# model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >



 [More...](#detailed-description)


`#include <TrialFunctionTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _FiniteElementType | **[FiniteElementType](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#typedef-finiteelementtype)**  |
| typedef FiniteElementType::ElementType | **[ElementType](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#typedef-elementtype)**  |
| typedef FiniteElementType::NodeType | **[NodeType](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#typedef-nodetype)**  |
| typedef FiniteElementType::NodeContainerType | **[NodeContainerType](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#typedef-nodecontainertype)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dim)+1, 1 > | **[BaryType](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#typedef-barytype)**  |
| typedef Eigen::Matrix< double, [nComponents](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-ncomponents), [dofPerElement](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dofperelement) > | **[ShapeFunctionMatrixType](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#typedef-shapefunctionmatrixtype)**  |
| typedef Eigen::Matrix< double, [nComponents](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-ncomponents) *[dim](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dim), [dofPerElement](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dofperelement) > | **[ShapeFunctionGradMatrixType](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#typedef-shapefunctiongradmatrixtype)**  |
| typedef Eigen::Matrix< double,([dim](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dim) *([dim](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dim)+1))/2, [dofPerElement](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dofperelement) > | **[ShapeFunctionDefMatrixType](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#typedef-shapefunctiondefmatrixtype)**  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[nodesPerElement](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-nodesperelement)**  |
| constexpr static int | **[nComponents](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-ncomponents)**  |
| constexpr static int | **[dim](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dim)**  |
| constexpr static int | **[dofPerNode](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dofpernode)**  |
| constexpr static int | **[dofPerElement](structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4#variable-dofperelement)**  |

## Detailed Description

```cpp
template <char _name,
int _nComponents,
typename _FiniteElementType >
struct model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >;
```


NOTE: if dofPerElement is too large, you may get the [Eigen](namespace_eigen) error OBJECT_ALLOCATED_ON_STACK_IS_TOO_BIG #define EIGEN_STACK_ALLOCATION_LIMIT 1000000 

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

Updated on 2026-07-29 at 15:38:56 +0000