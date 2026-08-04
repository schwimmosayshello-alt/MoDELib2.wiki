---
title: MicrostructureGeneration/StackingFaultTetrahedraIndividualSpecification.h

---

# MicrostructureGeneration/StackingFaultTetrahedraIndividualSpecification.h



## Namespaces

| Name           |
| -------------- |
| **[model](namespacemodel)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::StackingFaultTetrahedraIndividualSpecification](structmodel_1_1_stacking_fault_tetrahedra_individual_specification)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_StackingFaultTetrahedraIndividualSpecification_H_
#define model_StackingFaultTetrahedraIndividualSpecification_H_

#include <string>
#include <vector>
#include <Eigen/Dense>

#include <MicrostructureSpecificationBase.h>

namespace model
{

struct StackingFaultTetrahedraIndividualSpecification : public MicrostructureSpecificationBase
{
    std::vector<int> planeIDs;
    std::vector<int> areInverted;
    std::vector<double> sizes;
    Eigen::Matrix<double,Eigen::Dynamic,3> basePoints;

    
    StackingFaultTetrahedraIndividualSpecification();
    StackingFaultTetrahedraIndividualSpecification(const std::string& fileName);
};

}
#endif
```


-------------------------------

Updated on 2026-08-04 at 20:08:54 +0000
