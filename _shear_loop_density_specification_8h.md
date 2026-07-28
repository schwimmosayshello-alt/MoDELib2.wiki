---
title: MicrostructureGeneration/ShearLoopDensitySpecification.h

---

# MicrostructureGeneration/ShearLoopDensitySpecification.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::ShearLoopDensitySpecification](Classes/structmodel_1_1_shear_loop_density_specification.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_ShearLoopDensitySpecification_H_
#define model_ShearLoopDensitySpecification_H_


#include <string>
#include <vector>
#include <Eigen/Dense>

#include <MicrostructureSpecificationBase.h>

namespace model
{
    struct ShearLoopDensitySpecification : public MicrostructureSpecificationBase
    {
        double targetDensity_SI;
        int numberOfSides;
        double radiusDistributionMean_SI;
        double radiusDistributionStd_SI;
        std::vector<int> allowedGrainIDs;
        std::vector<int> allowedSlipSystemIDs;

        ShearLoopDensitySpecification();
        ShearLoopDensitySpecification(const std::string& fileName);
    };
}
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:46:05 +0000
