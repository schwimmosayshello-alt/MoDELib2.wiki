---
title: ParticleInteraction/ParticleSystemBase.h

---

# ParticleInteraction/ParticleSystemBase.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::ParticleSystemBase](Classes/classmodel_1_1_particle_system_base.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MODEL is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef _MODEL_ParticleSystemBase_h_
#define _MODEL_ParticleSystemBase_h_

#include <deque>
//#include <modelMacros.h> // model_checkInput
#include <FieldPoint.h>
#include <PointSource.h>
#include <SpatialCellObserver.h>


namespace model
{
    
    
    
    template <typename _ParticleType>
    class ParticleSystemBase :
    /* inheritance          */  public std::deque<_ParticleType> // iteration and fast insertion are priority
    {
        
    public:
        
        typedef _ParticleType ParticleType; // make ParticleType available outside the class
        typedef typename _ParticleType::PositionType PositionType;
        typedef SpatialCellObserver<_ParticleType,_ParticleType::dim> SpatialCellObserverType;
        typedef typename SpatialCellObserverType::SpatialCellType SpatialCellType;
        typedef std::deque<_ParticleType> ParticleContainerType;
        
        /**********************************************************************/
        template <typename ...AdditionalConstructorTypes>
        ParticleType* addParticle(const PositionType& p, const AdditionalConstructorTypes&... args)
        {
            this->emplace_back(p,args...);
            return &*this->rbegin();
        }
        
        /**********************************************************************/
        void clearParticles()
        {
            this->clear();
        }
        
        /**********************************************************************/
        const ParticleContainerType& particles() const
        {/*\returns the const base container of particles
          */
            return *static_cast<const ParticleContainerType* const>(this);
        }
        
        /**********************************************************************/
        const typename SpatialCellObserverType::CellMapType& cells() const
        {
            return SpatialCellObserverType::cells();
        }
        
        /**********************************************************************/
        static void setCellSize(const double& cellSize)
        {
            assert(cellSize>0.0);
            //            SpatialCellObserverType::cellSize=cellSize;
            SpatialCellObserverType::setCellSize(cellSize);
        }
        
        /**********************************************************************/
        template <typename OtherParticleType, typename FieldType,typename... OtherSourceTypes>
        void computeField(OtherParticleType& part, const OtherSourceTypes&... otherSources) const
        {
            if(static_cast<FieldPointBase<OtherParticleType,FieldType>* const>(&part)->enabled)
            {
                // Nearest-neighbor interaction
                typename SpatialCellType::CellMapType neighborCells(part.template neighborCells<_ParticleType>());
                
                for (typename SpatialCellType::CellMapType::const_iterator cIter =neighborCells.begin();
                     /*                                                 */ cIter!=neighborCells.end();
                     /*                                               */ ++cIter)
                {
                    for(typename SpatialCellType::ParticleContainerType::const_iterator qIter =cIter->second->particleBegin();
                        /*                                                           */ qIter!=cIter->second->particleEnd();
                        /*                                                         */ ++qIter)
                    {
                        //part.template field<FieldType>() += FieldType::compute(**qIter,part);
                        if(static_cast<const SingleSourcePoint<_ParticleType,FieldType>* const>(*qIter)->enabled)
                        {// source is enabled
                            *static_cast<FieldPointBase<OtherParticleType,FieldType>* const>(&part) += FieldType::compute(**qIter,part);
                        }
                    }
                }
                
                // Non-nearest-neighbor interaction
                if(FieldType::use_multipole)
                {
                    typename SpatialCellType::CellMapType farCells(part.template farCells<_ParticleType>());
                    //
                    //                    part.template field<FieldType>() += FieldType::multipole(part,farCells);
                    *static_cast<FieldPointBase<OtherParticleType,FieldType>* const>(&part) += FieldType::multipole(part,farCells);
                }
                
                // Add contribution of other sources
                if(sizeof...(OtherSourceTypes))
                {
                    *static_cast<FieldPointBase<OtherParticleType,FieldType>* const>(&part) += FieldType::addSourceContribution(part,otherSources...);
                }
            }
            
        }
        
        /**********************************************************************/
        template <class T>
        friend T& operator<< (T& os, const ParticleSystemBase<ParticleType>& system)
        {
            for (const auto& particle : system)
            {
                os << particle <<"\n";
            }
            return os;
        }
        
    };
    
    
    
} // end namespace
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:46:05 +0000
