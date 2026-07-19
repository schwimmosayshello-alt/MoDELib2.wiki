---
title: MicrostructureGeneration/PlanarLoopIndividualSpecification.h

---

# MicrostructureGeneration/PlanarLoopIndividualSpecification.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::PlanarLoopIndividualSpecification](Classes/structmodel_1_1_planar_loop_individual_specification.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_PlanarLoopIndividualSpecification_H_
#define model_PlanarLoopIndividualSpecification_H_


#include <string>
#include <vector>
#include <Eigen/Dense>

#include <MicrostructureSpecificationBase.h>

namespace model
{
    struct PlanarLoopIndividualSpecification : public MicrostructureSpecificationBase
    {
        
        typedef Eigen::Matrix<double,3,1> VectorDim;
        
        Eigen::Matrix<double,Eigen::Dynamic,3> loopPoints;
        VectorDim burgers;
        VectorDim normal;
        bool allowOutside;
        bool allowOverlap;
        
        PlanarLoopIndividualSpecification();
        PlanarLoopIndividualSpecification(const std::string& fileName);
    };
}
#endif
```


-------------------------------

Updated on 2026-07-19 at 19:11:59 +0000
