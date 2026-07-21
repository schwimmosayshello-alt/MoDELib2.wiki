---
title: Geometry/FiniteLineSegment.h

---

# Geometry/FiniteLineSegment.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::FiniteLineSegment](Classes/structmodel_1_1_finite_line_segment.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_FiniteLineSegment_H_
#define model_FiniteLineSegment_H_

#include <cfloat>
#include <tuple>
#include <map>
#include <Eigen/Dense>

#include <SegmentSegmentDistance.h>

namespace model
{
    
    template <int dim>
    struct FiniteLineSegment
    {
        
        typedef Eigen::Matrix<double,dim,1> VectorDim;
                
        VectorDim P0;
        VectorDim P1;
        
        /**********************************************************************/
        FiniteLineSegment(const VectorDim& p0,
                          const VectorDim& p1);
        
        /**********************************************************************/
        VectorDim snap(const VectorDim& x) const;

        /**********************************************************************/
        VectorDim snapToInfiniteLine(const VectorDim& x) const;

        

        
        /**********************************************************************/
        SegmentSegmentDistance<dim> distanceTo(const FiniteLineSegment<dim>& other,
                                               const double& degeneracyValue=0.0) const;
        
        /**********************************************************************/
        double distanceTo(const VectorDim& x) const;
        
        /**********************************************************************/
        bool contains(const VectorDim& x) const;
        
        /**********************************************************************/
        double length() const;
        
        /**********************************************************************/
        bool hasZeroLength() const;
        
        /**********************************************************************/
        VectorDim center() const;
        
    };
    
}
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:47:53 +0000
