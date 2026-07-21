---
title: Geometry/PlanePlaneIntersection.h

---

# Geometry/PlanePlaneIntersection.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::PlanePlaneIntersection](Classes/structmodel_1_1_plane_plane_intersection.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_PlanePlaneIntersection_H_
#define model_PlanePlaneIntersection_H_

#include <tuple>
#include <map>
#include <Eigen/Dense>
#include <Eigen/Cholesky>
#include <Plane.h>

namespace model
{
    
    template <int dim>
    struct PlanePlaneIntersection
    {
        enum IntersectionType {PARALLEL,COINCIDENT,INCIDENT};
        typedef Eigen::Matrix<double,dim,1> VectorDimD;
        typedef std::tuple<IntersectionType,VectorDimD,VectorDimD> SolutionType;
        
        
        /**********************************************************************/
        static bool checkIntersection(const VectorDimD& C,
                                      const VectorDimD& p1,
                                      const VectorDimD& n1,
                                      const VectorDimD& p2,
                                      const VectorDimD& n2,
                                      const double& tol);
        
        /**********************************************************************/
        static SolutionType findIntersection(const VectorDimD& p1,
                                             const VectorDimD& N1,
                                             const VectorDimD& p2,
                                             const VectorDimD& N2,
                                             const double& tol);
        
        
    public:
        
        
        const SolutionType sol;
        const IntersectionType& type;
        const VectorDimD& P;
        const VectorDimD& d;
        
        /**********************************************************************/
        PlanePlaneIntersection(const VectorDimD& p1,
                              const VectorDimD& n1,
                              const VectorDimD& p2,
                              const VectorDimD& n2,
                               const double& tolerance=FLT_EPSILON);

        /**********************************************************************/
        PlanePlaneIntersection(const Plane<dim>& plane0,
                              const Plane<dim>& plane1,
                               const double& tolerance=FLT_EPSILON);
        
    };
    
}
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:47:53 +0000
