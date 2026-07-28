---
title: FEM/JGNselector.h

---

# FEM/JGNselector.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::JGNselector](Classes/structmodel_1_1_j_g_nselector.md)**  |
| struct | **[model::JGNselector< 1 >](Classes/structmodel_1_1_j_g_nselector_3_011_01_4.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_JGNselector_H_
#define model_JGNselector_H_

#include <Eigen/Dense>

namespace model
{
    template <int cols>
    struct JGNselector
    {
                template <int dim>
        static Eigen::Matrix<double,dim,1> jGN(const Eigen::Matrix<double,dim,1>& jgn)
        {
            static_assert(cols==dim,"DerivedEval MUST HAVE EXACTLY either one or dim COLUMNS");
            return jgn;
                }
        
    };
    
    template <>
    struct JGNselector<1>
    {
                template <int dim>
        static double jGN(const Eigen::Matrix<double,dim,1>& jgn)
        {
            return jgn.norm();
                }
        
    };
    
}       // close namespace
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
