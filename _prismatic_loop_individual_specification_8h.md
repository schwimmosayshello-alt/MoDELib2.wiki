---
title: MicrostructureGeneration/PrismaticLoopIndividualSpecification.h

---

# MicrostructureGeneration/PrismaticLoopIndividualSpecification.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::PrismaticLoopIndividualSpecification](Classes/structmodel_1_1_prismatic_loop_individual_specification.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_PrismaticLoopIndividualSpecification_H_
#define model_PrismaticLoopIndividualSpecification_H_

#include <string>
#include <vector>
#include <Eigen/Dense>

#include <MicrostructureSpecificationBase.h>

namespace model
{

struct PrismaticLoopIndividualSpecification : public MicrostructureSpecificationBase
{
    std::vector<int> slipSystemIDs;
    std::vector<double> loopRadii;
    Eigen::Matrix<double,Eigen::Dynamic,3> loopCenters;
    std::vector<double> glideSteps;

    
    PrismaticLoopIndividualSpecification();
    PrismaticLoopIndividualSpecification(const std::string& fileName);
};

}
#endif
```


-------------------------------

Updated on 2026-07-21 at 19:07:56 +0000
