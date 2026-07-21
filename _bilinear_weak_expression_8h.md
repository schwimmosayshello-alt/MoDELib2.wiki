---
title: FEM/BilinearWeakExpression.h

---

# FEM/BilinearWeakExpression.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::BilinearWeakExpression](Classes/structmodel_1_1_bilinear_weak_expression.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_BilinearWeakExpression_H_
#define model_BilinearWeakExpression_H_


#include <BilinearWeakExpression.h>


namespace model
{
    
    template <typename LHS, typename RHS>
    class WeakProblem;

    
    /**************************************************************************/
        /**************************************************************************/
    template <typename Derived>
        struct BilinearWeakExpression
    {
        /**********************************************************************/
        Derived& derived()
        {
            return *static_cast<Derived*>(this);
        }
        
        /**********************************************************************/
        Derived* p_derived()
        {
            return  static_cast<Derived*>(this);
        }
        
        /**********************************************************************/
        const Derived& derived() const
        {
            return *static_cast<const Derived*>(this);
        }
        
        /**********************************************************************/
        const Derived* p_derived() const
        {
            return  static_cast<const Derived*>(this);
        }
        
        /**********************************************************************/
        operator const Derived&() const
        {
            return derived();
        }
                
    };
    
    
    /**********************************************************************/
    template< typename B,typename L>
    WeakProblem<B,L> operator==(const BilinearWeakExpression<B>& bwe,
                               const LinearWeakExpression<L>& lwe)
    {
        return WeakProblem<B,L>(bwe.derived(),lwe.derived());
    }
    
    /**********************************************************************/
    template< typename B,typename L>
    WeakProblem<B,L> operator==(BilinearWeakExpression<B>&& bwe,
                                const LinearWeakExpression<L>& lwe)
    {
        return WeakProblem<B,L>(std::move(bwe.derived()),lwe.derived());
    }
    
    /**********************************************************************/
    template< typename B,typename L>
    WeakProblem<B,L> operator==(const BilinearWeakExpression<B>& bwe,
                                LinearWeakExpression<L>&& lwe)
    {
        return WeakProblem<B,L>(bwe.derived(),std::move(lwe.derived()));
    }
    /**********************************************************************/
    template< typename B,typename L>
    WeakProblem<B,L> operator==(BilinearWeakExpression<B>&& bwe,
                                LinearWeakExpression<L>&& lwe)
    {
        return WeakProblem<B,L>(std::move(bwe.derived()),std::move(lwe.derived()));
    }
    
}       // close namespace
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:38:12 +0000
