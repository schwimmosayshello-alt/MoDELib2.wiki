---
title: PolycrystallineMaterials/BCClattice.h

---

# PolycrystallineMaterials/BCClattice.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::BCClattice](Classes/structmodel_1_1_b_c_clattice.md)**  |
| struct | **[model::BCClattice< 3 >](Classes/structmodel_1_1_b_c_clattice_3_013_01_4.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */


#ifndef model_BCClattice_H_
#define model_BCClattice_H_

#include <memory>
#include <vector>
#include <Eigen/Dense>

#include <LatticeModule.h>
#include <SlipSystem.h>
#include <PolycrystallineMaterialBase.h>
//#include <DislocationMobilityBCC.h>
#include <RationalLatticeDirection.h>
#include <SingleCrystalTraits.h>
#include <DislocationMobilitySelector.h>
//#include <DislocationMobilityBCC.h>
//#include <SecondPhase.h>

namespace model
{

    template<int dim>
    struct BCClattice
    {
        
    };

    template<>
    struct BCClattice<3>
    {
        static constexpr int dim=3;
        typedef Eigen::Matrix<double,dim,1> VectorDimD;
        typedef Eigen::Matrix<long int,dim,1> VectorDimI;
        typedef LatticeVector<dim> LatticeVectorType;
        typedef typename TypeTraits<SingleCrystalBase<dim>>::LatticeType LatticeType;
        typedef typename TypeTraits<SingleCrystalBase<dim>>::MatrixDim MatrixDim;
        typedef typename TypeTraits<SingleCrystalBase<dim>>::PlaneNormalContainerType PlaneNormalContainerType;
        typedef typename TypeTraits<SingleCrystalBase<dim>>::SlipSystemContainerType SlipSystemContainerType;
        typedef typename TypeTraits<SingleCrystalBase<dim>>::SecondPhaseContainerType SecondPhaseContainerType;
        
        static Eigen::Matrix<double,dim,dim> getLatticeBasis();
        static PlaneNormalContainerType planeNormals(const PolycrystallineMaterialBase& material,const LatticeType& lat);
        static SlipSystemContainerType slipSystems(const PolycrystallineMaterialBase& material,const LatticeType& lat,const PlaneNormalContainerType& plN);
        static SecondPhaseContainerType secondPhases(const PolycrystallineMaterialBase& material,const LatticeType& lat,const PlaneNormalContainerType& plN);
    };
}
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:46:05 +0000
