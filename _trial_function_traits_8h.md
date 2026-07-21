---
title: FEM/TrialFunctionTraits.h

---

# FEM/TrialFunctionTraits.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::TypeTraits< TrialFunction< _name, _nComponents, _FiniteElementType > >](Classes/structmodel_1_1_type_traits_3_01_trial_function_3_01__name_00_01__n_components_00_01___finite_element_type_01_4_01_4.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_TrialFunctionTraits_H_
#define model_TrialFunctionTraits_H_

#include <Eigen/Dense>
#include <TypeTraits.h>


namespace model
{
    
    template<char name,int nComponents, typename _FiniteElementType>
        class TrialFunction;
    
    template<typename TrialExpressionType>
        struct TestExpression;
    
    template<typename Derived>
        struct TrialExpressionBase;
    
    template<char _name, int _nComponents, typename _FiniteElementType>
        struct TypeTraits<TrialFunction<_name,_nComponents,_FiniteElementType> >
    {
        typedef _FiniteElementType FiniteElementType;
        typedef typename FiniteElementType::ElementType ElementType;
        typedef typename FiniteElementType::NodeType NodeType;
        typedef typename FiniteElementType::NodeContainerType NodeContainerType;
        
        constexpr static int nodesPerElement=ElementType::nodesPerElement;
        constexpr static int nComponents=_nComponents;
        constexpr static int dim=FiniteElementType::dim;
        constexpr static int dofPerNode=ElementType::dofPerNode(nComponents);
        constexpr static int dofPerElement=dofPerNode*nodesPerElement;
        
        typedef Eigen::Matrix<double,dim+1,1> BaryType;
        typedef Eigen::Matrix<double,nComponents,dofPerElement> ShapeFunctionMatrixType;
        typedef Eigen::Matrix<double,nComponents*dim,dofPerElement> ShapeFunctionGradMatrixType;
        typedef Eigen::Matrix<double,(dim*(dim+1))/2,dofPerElement> ShapeFunctionDefMatrixType;
    };
    
           
}       // close namespace
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:47:53 +0000
