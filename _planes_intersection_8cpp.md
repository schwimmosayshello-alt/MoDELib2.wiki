---
title: Geometry/PlanesIntersection.cpp

---

# Geometry/PlanesIntersection.cpp



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_PlanesIntersection_cpp_
#define model_PlanesIntersection_cpp_

#include <iostream>
#include <PlanesIntersection.h>

//#include <Plane.h>

namespace model
{
    
    
        
        template<int dim>
        PlanesIntersection<dim>::PlanesIntersection(const MatrixDimDynamic& N, const MatrixDimDynamic& P, const double& tol) :
        /* init */ NP(std::make_pair(N,P))
        /* init */,svd(SVDsolverType().setThreshold(tol).compute(NP.first,Eigen::ComputeThinU | Eigen::ComputeThinV))
        {// Ax=b
        }
        
        template<int dim>
        std::pair<bool,typename PlanesIntersection<dim>::VectorDim> PlanesIntersection<dim>::snap(const VectorDim& x) const
        {
            Eigen::Matrix<double,Eigen::Dynamic,1> b(Eigen::Matrix<double,Eigen::Dynamic,1>::Zero(NP.first.cols(),1));
            Eigen::Matrix<double,Eigen::Dynamic,1> b1(Eigen::Matrix<double,Eigen::Dynamic,1>::Zero(NP.first.cols(),1));
            for(int k=0;k<NP.first.cols();++k)
            {
                b(k)=NP.first.col(k).dot(x-NP.second.col(k));
                b1(k)=NP.first.col(k).dot(NP.second.col(k));
            }
            
            const int r(svd.rank());
            const Eigen::MatrixXd Vr(svd.matrixV().block(0,0,NP.first.cols(),r));
            const Eigen::VectorXd Sinv2(svd.singularValues().segment(0,r).array().pow(-2).matrix());
            const Eigen::VectorXd lam(Vr*Sinv2.asDiagonal()*Vr.transpose()*b);
            const VectorDim y(x-NP.first*lam);
                        
            const double b1norm2(b1.squaredNorm());
            if(b1norm2>svd.threshold())
            {
                if((NP.first.transpose()*y-b1).squaredNorm()/b1norm2<svd.threshold())
                {// y belongs to planes
                    return std::make_pair(true,y);
                }
                else
                {
                    return std::make_pair(false,y);
                }
            }
            else
            {
                if((NP.first.transpose()*y-b1).squaredNorm()<svd.threshold())
                {// y belongs to planes
                    return std::make_pair(true,y);
                }
                else
                {
                    return std::make_pair(false,y);
                }
            }
        }
    
template struct PlanesIntersection<1>;
template struct PlanesIntersection<2>;
template struct PlanesIntersection<3>;

}
#endif
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000
