---
title: Lattices_NEW/Lattices_NEW/LatticeDirection.h

---

# Lattices_NEW/Lattices_NEW/LatticeDirection.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)**  |




## Source code

```cpp
/* This file is part of model.
 *
 * MoDELib is distributed without any warranty under the MIT License.
 */


#ifndef model_LatticeDirection_h_
#define model_LatticeDirection_h_

#include <LatticeModule.h>

namespace model
{
    template <int dim>
    struct LatticeDirection : public LatticeVector<dim>
    {
        typedef typename LatticeCore<dim>::IntScalarType IntScalarType;
        
        LatticeDirection(const LatticeVector<dim>& v) ;
        
    };
    
} // end namespace
#endif
```


-------------------------------

Updated on 2026-07-19 at 19:11:59 +0000
