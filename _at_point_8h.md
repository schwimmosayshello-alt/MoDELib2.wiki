---
title: FEM/AtPoint.h

---

# FEM/AtPoint.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::AtPoint](Classes/classmodel_1_1_at_point.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_AtPoint_H_
#define model_AtPoint_H_

#include <Eigen/Dense>

namespace model
{
    class AtPoint
    {
        

        
    public:
        
        const Eigen::VectorXd P0;
        
        /**************************************/
        template <typename FiniteElementType>
        AtPoint(const FiniteElementType&,
                const Eigen::VectorXd& P0_in) :
        P0(P0_in)
        {

        }
        
        /**************************************/
        template <typename NodeType>
        bool operator()(const NodeType& node) const
        {
            return (node.P0-P0).norm()<FLT_EPSILON;
            
        }
        
    };
    
    
}       // close namespace
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:47:53 +0000
