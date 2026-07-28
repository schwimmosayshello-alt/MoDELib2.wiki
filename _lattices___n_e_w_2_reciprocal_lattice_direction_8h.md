---
title: Lattices_NEW/Lattices_NEW/ReciprocalLatticeDirection.h

---

# Lattices_NEW/Lattices_NEW/ReciprocalLatticeDirection.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)**  |




## Source code

```cpp
/* This file is part of model.
 *
 * MoDELib is distributed without any warranty under the MIT License.
 */


#ifndef model_ReciprocalLatticeDirection_h_
#define model_ReciprocalLatticeDirection_h_

#include <LatticeModule.h>

namespace model
{
    template <int dim>
    struct ReciprocalLatticeDirection :
    /* inherits */ public ReciprocalLatticeVector<dim>
    {
        typedef typename LatticeCore<dim>::IntScalarType IntScalarType;


        ReciprocalLatticeDirection(const ReciprocalLatticeVector<dim>& v) ;
                
    };
    
} // end namespace
#endif
```


-------------------------------

Updated on 2026-07-28 at 15:02:39 +0000
