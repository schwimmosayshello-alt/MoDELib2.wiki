---
title: FEM/SymTensorToVoigt.h

---

# FEM/SymTensorToVoigt.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::SymTensorToVoigt](Classes/structmodel_1_1_sym_tensor_to_voigt.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_SymTensorToVoigt_H_
#define model_SymTensorToVoigt_H_

#include <Eigen/Dense>

namespace model
{
    template <int dim>
    struct SymTensorToVoigt
    {
        
        static int t2v(const int& i,const int& j)
        {
            if(i>=j)
            {
                assert(j>=0 && i<dim);
                const int k(i-j);
                return k*dim-k*(k-1)/2+j;
            }
            else
            {
                return t2v(j,i);
            }
        }
        
    };
}
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:38:12 +0000
