---
title: DislocationDynamics/SimplexBndNormal.h

---

# DislocationDynamics/SimplexBndNormal.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::SimplexBndNormal](Classes/classmodel_1_1_simplex_bnd_normal.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_SimplexBndNormal_H_
#define model_SimplexBndNormal_H_

#include <Eigen/Dense>
#include <Simplex.h>

namespace model
{
    
    class SimplexBndNormal
    {
        
    public:
        
        // make dim available outside class
        constexpr static int dim=3;
        typedef Eigen::Matrix<double,dim,1> VectorDim;
        
        /**********************************************************************/
        static VectorDim get_boundaryNormal(const VectorDim& P,
                                     const Simplex<dim,dim>& simplex,
                                     const double& dmax);
        
        
    };
    
    
    
    
} // close namespace
#endif
```


-------------------------------

Updated on 2026-07-28 at 15:02:39 +0000
