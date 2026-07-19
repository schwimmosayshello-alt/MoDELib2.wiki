---
title: MicrostructureGeneration/PrismaticLoopDensitySpecification.h

---

# MicrostructureGeneration/PrismaticLoopDensitySpecification.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::PrismaticLoopDensitySpecification](Classes/structmodel_1_1_prismatic_loop_density_specification.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_PrismaticLoopDensitySpecification_H_
#define model_PrismaticLoopDensitySpecification_H_

#include <string>
#include <vector>
#include <Eigen/Dense>

#include <MicrostructureSpecificationBase.h>

namespace model
{

struct PrismaticLoopDensitySpecification : public MicrostructureSpecificationBase
{
    double targetDensity;
    double radiusDistributionMean;
    double radiusDistributionStd;
    std::vector<int> allowedGrainIDs;
    std::vector<int> allowedSlipSystemIDs;

    PrismaticLoopDensitySpecification();
    PrismaticLoopDensitySpecification(const std::string& fileName);
};

}
#endif
```


-------------------------------

Updated on 2026-07-19 at 19:11:59 +0000
