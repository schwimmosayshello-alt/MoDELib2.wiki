---
title: MicrostructureGeneration/ShearLoopIndividualSpecification.h

---

# MicrostructureGeneration/ShearLoopIndividualSpecification.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::ShearLoopIndividualSpecification](Classes/structmodel_1_1_shear_loop_individual_specification.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_ShearLoopIndividualSpecification_H_
#define model_ShearLoopIndividualSpecification_H_


#include <string>
#include <vector>
#include <Eigen/Dense>

#include <MicrostructureSpecificationBase.h>

namespace model
{
    struct ShearLoopIndividualSpecification : public MicrostructureSpecificationBase
    {
        std::vector<int> slipSystemIDs;
        std::vector<double> loopRadii;
        Eigen::Matrix<double,Eigen::Dynamic,3> loopCenters;
        std::vector<int> loopSides;
        
        ShearLoopIndividualSpecification();
        ShearLoopIndividualSpecification(const std::string& fileName);
    };
}
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
