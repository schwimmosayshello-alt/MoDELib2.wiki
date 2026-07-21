---
title: Geometry/SplineBase.h

---

# Geometry/SplineBase.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::SplineBase](Classes/structmodel_1_1_spline_base.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_SPLINEBASE_H_
#define model_SPLINEBASE_H_

namespace model
{
    
    template<int dim,int corder>
    struct SplineBase
    {
        static constexpr double chordal=1.0;
        static constexpr double centripetal=0.5;
        static constexpr double uniform=0.0;
        
        static constexpr int Ncoeff= 2*(corder+1);
        static constexpr int  pOrder= 2*corder+1;
        static constexpr int  Ndof  = dim*Ncoeff;
        //        static constexpr int  eigenSize=pOrder*pOrder;
        
    };
        
}

#endif
```


-------------------------------

Updated on 2026-07-21 at 18:38:12 +0000
