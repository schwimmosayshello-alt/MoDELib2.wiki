---
title: FEM/TestExpression.h

---

# FEM/TestExpression.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::TestExpression](Classes/structmodel_1_1_test_expression.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_TestExpression_H_
#define model_TestExpression_H_

#include <utility> // for std::move
#include <ExpressionRef.h>

namespace model
{
    
    /**************************************************************************/
    /**************************************************************************/
    template<typename TrialExpressionType>
    struct TestExpression 
    {
        
        typedef TestExpression<TrialExpressionType> TestExpressionType;
        typedef typename TrialExpressionType::ShapeFunctionMatrixType     ShapeFunctionMatrixType;
        typedef typename TrialExpressionType::BaryType BaryType;
        typedef typename TrialExpressionType::ElementType ElementType;
        
        ExpressionRef<TrialExpressionType> trialExp;
        
        /**********************************************************************/
        TestExpression(const TrialExpressionType& trialExp_in) :
        /* init list */ trialExp(trialExp_in)
        {
            
        }
        
        /**********************************************************************/
        TestExpression(TrialExpressionType&& trialExp_in) :
        /* init list */ trialExp(std::move(trialExp_in))
        {
            
        }
        
        /**********************************************************************/
        ShapeFunctionMatrixType sfm(const ElementType& ele,
                                           const BaryType& bary) const
        {
            return trialExp().sfm(ele,bary);
        }
        
    };
    
}
#endif



//    template<typename Derived>
//    struct TestExpression
//    {
//        /**********************************************************************/
//        Derived& derived()
//        {/*!\returns A reference to the Derived object
//          */
//            return *static_cast<Derived*>(this);
//        }
//
//        /**********************************************************************/
//        Derived* p_derived()
//        {/*!\returns A pointer to the Derived object
//          */
//            return  static_cast<Derived*>(this);
//        }
//
//        /**********************************************************************/
//        const Derived& derived() const
//        {/*! A const reference to the Derived object
//          */
//            return *static_cast<const Derived*>(this);
//        }
//
//        /**********************************************************************/
//        const Derived* p_derived() const
//        {/*!\returns A pointer to the const Derived object
//          */
//            return  static_cast<const Derived*>(this);
//        }
//
//        /**********************************************************************/
//        operator const Derived&() const
//        {/*!\returns the const Derived object (cast operator)
//          */
//            return derived();
//        }
//    };

/**************************************************************************/
/**************************************************************************/
//      template<typename TrialExpressionType>
//      struct TestExpression : public TrialExpressionType
//    {
//
//        typedef TestExpression<TrialExpressionType> TestExpressionType ;
//
//        /**********************************************************************/
//        TestExpression(const TrialExpressionType& trialExp) :
//        /* init list */ TrialExpressionType(trialExp)
//        {
//
//        }
//
//    };
```


-------------------------------

Updated on 2026-07-21 at 18:47:53 +0000
