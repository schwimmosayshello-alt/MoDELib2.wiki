---
title: Math/MatrixCompanion.h

---

# Math/MatrixCompanion.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::MatrixCompanion](Classes/classmodel_1_1_matrix_companion.md)**  |
| class | **[model::MatrixCompanion< 1 >](Classes/classmodel_1_1_matrix_companion_3_011_01_4.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_MatrixCompanion_h_
#define model_MatrixCompanion_h_

#include <Eigen/Dense>
#include <assert.h>
#include <cfloat>


namespace model
{
    
    
    template <int pOrder>
    class MatrixCompanion
    {
        enum{Ncoeff=pOrder+1};
        typedef Eigen::Matrix<double,1,Ncoeff> VectorNcoeff;
        typedef Eigen::Matrix<double,pOrder,pOrder> MatrixPorder;
        typedef Eigen::EigenSolver<Eigen::MatrixXd> EigenSolverType;
        
    public:
        
        const VectorNcoeff coeffs;
        const Eigen::MatrixXd cM; // the matrix companion
        const EigenSolverType es;
        const size_t rootSize;
        
        /**********************************************************************/
        MatrixCompanion(const VectorNcoeff& coeffsIN) :
        /* init list */ coeffs(coeffsIN),
        /* init list */ cM(getCM(coeffsIN)),
        /* init list */ es(cM),
        /* init list */ rootSize(cM.rows())
        {
        }
        
        /**********************************************************************/
        typename EigenSolverType::ComplexScalar root(const int& i) const
        {
            return es.eigenvalues()(i);
        }
        
        
        /**********************************************************************/
        static Eigen::MatrixXd getCM(const VectorNcoeff& coeffsIN)
        {
            
            //assert(std::fabs(coeffsIN(0))>FLT_EPSILON && "COEFFICIENT OF HIGHEST DEGREE CANNOT BE 0");
            
            Eigen::MatrixXd temp;
            
            if ( std::fabs(coeffsIN(0))>FLT_EPSILON)
            {
                temp=MatrixPorder::Zero();
                temp.row(0)=coeffsIN.template segment<pOrder>(1)/(-coeffsIN(0));
                temp.template block<pOrder-1,pOrder-1>(1,0).setIdentity();
            }
            else
            {
                temp=MatrixCompanion<pOrder-1>::getCM(coeffsIN.template segment<pOrder>(1));
            }
            
            return temp;
        }
        
    };
    
    /**********************************************************************/
    /**********************************************************************/
    template <>
    class MatrixCompanion<1>
    {
        enum{pOrder=1};
        enum{Ncoeff=pOrder+1};
        typedef Eigen::Matrix<double,1,Ncoeff> VectorNcoeff;
        typedef Eigen::Matrix<double,pOrder,pOrder> MatrixPorder;
        typedef Eigen::EigenSolver<Eigen::MatrixXd> EigenSolverType;
        
        
        
    public:
        
        const VectorNcoeff coeffs;
        const Eigen::MatrixXd cM; // the matrix companion
        const EigenSolverType es;
        const size_t rootSize;

        
        MatrixCompanion(const VectorNcoeff& coeffsIN) :
        /* init list */ coeffs(coeffsIN),
        /* init list */ cM(getCM(coeffsIN)),
        /* init list */ es(cM),
        /* init list */ rootSize(cM.rows())
        {
            
        }
        
        /**********************************************************************/
        typename EigenSolverType::ComplexScalar root(const int& i) const
        {
            return es.eigenvalues()(i);
        }
        
        /**********************************************************************/
        static MatrixPorder getCM(const VectorNcoeff& coeffsIN)
        {
            assert(std::fabs(coeffsIN(0))>FLT_EPSILON && "COEFFICIENT OF HIGHEST DEGREE CANNOT BE 0");
            MatrixPorder temp(MatrixPorder::Zero());
            temp.row(0)=coeffsIN.segment<pOrder>(1)/(-coeffsIN(0));
            return temp;
        }
        
    };
    
    
} // close namespace model
#endif
```


-------------------------------

Updated on 2026-07-28 at 15:02:39 +0000
