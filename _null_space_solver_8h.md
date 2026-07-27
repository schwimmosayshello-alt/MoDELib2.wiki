---
title: Math/NullSpaceSolver.h

---

# Math/NullSpaceSolver.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::NullSpaceSolver](Classes/classmodel_1_1_null_space_solver.md)**  |




## Source code

```cpp

#ifndef _model_NullSpaceSolver_h_
#define _model_NullSpaceSolver_h_

#include <chrono>
#include <Eigen/Sparse>
#include <Eigen/SparseQR>
#include <SparseNullSpace.h>

#ifdef _MODEL_PARDISO_SOLVER_
#include <Eigen/PardisoSupport>
#endif

namespace model
{
    
    template<typename SparseMatrixType>
    class NullSpaceSolver
    {
        
        typedef typename SparseMatrixType::Scalar Scalar;
        
        
        const SparseNullSpace<SparseMatrixType> sNs;
        const SparseMatrixType KY;
        //        SparseMatrixType CY;
        //        SparseMatrixType ZTKZ;
        
        Eigen::VectorXd _y;
        Eigen::VectorXd _z;
        

        
#ifdef _MODEL_PARDISO_SOLVER_
        Eigen::PardisoLLT<SparseMatrixType> solver1;
        Eigen::PardisoLLT<SparseMatrixType> solver2;
#else
        Eigen::SimplicialLLT<SparseMatrixType> solver1;
        Eigen::SimplicialLLT<SparseMatrixType> solver2;
#endif
        
    public:
        
        /********************************************************/
        NullSpaceSolver(const SparseMatrixType& K,
                        const SparseMatrixType& C) :
        /* init */ sNs(C)
        /* init */,KY(K*sNs.matrixY())
        {
            
            
            
            //            CY=C*sNs.matrixY();
            //            ZTKZ=sNs.matrixZ().transpose()*K*sNs.matrixZ();
            //
            //            solver1.factorize(CY);
            //            solver2.factorize(ZTKZ);
            
            solver1.factorize(C*sNs.matrixY());
            solver2.factorize(sNs.matrixZ().transpose()*K*sNs.matrixZ());
            
        }
        
        /********************************************************/
        Eigen::VectorXd solve(const Eigen::VectorXd& f, const Eigen::VectorXd& g)
        {            _y=solver1.solve(g);
            _z=solver2.solve((sNs.matrixZ().transpose()*(f-KY*_y)).eval());
            return sNs.matrixY()*_y+sNs.matrixZ()*_z;
        }
        
        /********************************************************/
        Eigen::VectorXd solve(const Eigen::VectorXd& f)
        {
            _y.setZero(sNs.matrixY().cols());
            _z=solver2.solve((sNs.matrixZ().transpose()*f).eval());
            return sNs.matrixZ()*_z;
        }
        
        /********************************************************/
        const Eigen::VectorXd& y() const
        {
            return _y;
        }
        
        /********************************************************/
        const Eigen::VectorXd& z() const
        {
            return _z;
        }
        
        const SparseMatrixType& matrixZ() const
        {
            return sNs.matrixZ();
        }
        
        const SparseMatrixType& matrixY() const
        {
            return sNs.matrixY();
        }
    };
    
}

#endif
```


-------------------------------

Updated on 2026-07-27 at 18:56:12 +0000
