---
title: PolycrystallineMaterials/SingleCrystalTraits.h

---

# PolycrystallineMaterials/SingleCrystalTraits.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::TypeTraits< SingleCrystalBase< dim > >](Classes/structmodel_1_1_type_traits_3_01_single_crystal_base_3_01dim_01_4_01_4.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */


#ifndef model_SingleCrystalTraits_H_
#define model_SingleCrystalTraits_H_

#include <string>
#include <vector>
#include <tuple>
#include <memory>
#include <map>

#include <TypeTraits.h>
#include <GlidePlaneBase.h>
#include <SlipSystem.h>
#include <SecondPhase.h>

namespace model
{
    template<int dim>
    struct SingleCrystalBase;

    template<int dim>
    struct TypeTraits<SingleCrystalBase<dim>>
    {
        typedef Lattice<dim> LatticeType;
        typedef Eigen::Matrix<double,dim,dim> MatrixDim;
        typedef std::map<size_t,std::shared_ptr<GlidePlaneBase>> PlaneNormalContainerType;
        typedef std::map<size_t,std::shared_ptr<SlipSystem>> SlipSystemContainerType;
        typedef std::map<size_t,std::shared_ptr<SecondPhase<dim>>> SecondPhaseContainerType;
    };
    
}
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:38:12 +0000
