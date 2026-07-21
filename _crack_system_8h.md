---
title: DiscreteCrackMechanics/CrackSystem.h

---

# DiscreteCrackMechanics/CrackSystem.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::CrackSystem](Classes/classmodel_1_1_crack_system.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_CrackSystem_H_
#define model_CrackSystem_H_

#include <Eigen/Dense>

namespace model
{
    template <int dim>
    class CrackSystem
    {
        
        typedef Eigen::Matrix<double,dim,1> VectorDim;
        typedef Eigen::Matrix<double,dim,dim> MatrixDim;
        
    public:
        
        /**********************************************************************/
        VectorDim displacement(const VectorDim&) const
        {
            return VectorDim::Zero();
        }
        
        /**********************************************************************/
        template<typename ElementType>
        void displacement(std::vector<FEMnodeEvaluation<ElementType,dim,1>>&) const
        {

        }
        
        /**********************************************************************/
        MatrixDim stress(const VectorDim&) const
        {
            return MatrixDim::Zero();
        }
        
        /**********************************************************************/
        MatrixDim plasticDistortion() const
        {
            return MatrixDim::Zero();
        }
        
        /**********************************************************************/
        MatrixDim plasticDistortionRate() const
        {
            return MatrixDim::Zero();
        }
        
    };
}
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:47:53 +0000
