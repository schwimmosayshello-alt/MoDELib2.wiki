---
title: Lattices_NEW/Lattices_NEW/RationalMatrix.h

---

# Lattices_NEW/Lattices_NEW/RationalMatrix.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::RationalMatrix](Classes/classmodel_1_1_rational_matrix.md)**  |




## Source code

```cpp
/* This file is part of model.
 *
 * MoDELib is distributed without any warranty under the MIT License.
 */


#ifndef model_RationalMatrix_h_
#define model_RationalMatrix_h_

#include <LatticeCore.h>
#include <BestRationalApproximation.h>

namespace model
{
    
    template <int dim>
    class RationalMatrix
    {
        typedef typename LatticeCore<dim>::IntScalarType IntScalarType;
        typedef typename LatticeCore<dim>::VectorDimD VectorDimD;
        typedef typename LatticeCore<dim>::MatrixDimD MatrixDimD;
        typedef typename LatticeCore<dim>::VectorDimI VectorDimI;
        typedef typename LatticeCore<dim>::MatrixDimI MatrixDimI;

        static constexpr int64_t maxDen=100000;
        static std::pair<MatrixDimI,IntScalarType> compute(const MatrixDimD& R);
        
        const std::pair<MatrixDimI,IntScalarType> returnPair;
        
    public:
        
        const MatrixDimI& integerMatrix;
        const IntScalarType& mu;
        
        RationalMatrix(const MatrixDimD& R) ;
        RationalMatrix(const MatrixDimI& Rn,const IntScalarType& Rd);
        MatrixDimD asMatrix() const;

    };

} // end namespace
#endif
```


-------------------------------

Updated on 2026-07-28 at 15:02:39 +0000
