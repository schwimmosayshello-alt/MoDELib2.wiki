---
title: Quadrature/GaussLegendreRecursiveRelation.h

---

# Quadrature/GaussLegendreRecursiveRelation.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::GaussLegendreRecursiveRelation](Classes/structmodel_1_1_gauss_legendre_recursive_relation.md)** <br>The P_n(x) = (2n-1)/n * x * P_(n-1) - (n-1)/n * P_(n-2)  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the 
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_GAUSSLEGENDRERECURSIVERELATION_H_
#define model_GAUSSLEGENDRERECURSIVERELATION_H_


#include <assert.h>

namespace model {

        /**************************************************/
        /* GaussLegendreRecursiveRelation:  */
        /**************************************************/
//      template<short unsigned int qOrder>
        struct GaussLegendreRecursiveRelation
    {
                
                static double a(const int& n){
                        return (2.0*n-1.0)/n;
                }
                
                static double b(const int& n){
                        return 0.0*n;
                }
                
                static double c(const int& n){
                        return (n-1.0)/n;
                }
                
        };
        
                
        
} // namespace model
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
