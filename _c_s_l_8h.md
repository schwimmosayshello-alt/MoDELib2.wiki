---
title: Lattices/CSL.h

---

# Lattices/CSL.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::CSL](Classes/classmodel_1_1_c_s_l.md)**  |




## Source code

```cpp
/* This file is part of PIL, the Particle Interaction Library.
 *
 *
 * MODEL is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_CSL_h_
#define model_CSL_h_

#include <cfloat> // FLT_EPSILON
#include <Eigen/Dense>
#include <SmithDecomposition.h>
#include <Lattice.h>
#include <LatticeTransitionMatrix.h>
#include <LLL.h>
#include <RLLL.h>


namespace model
{
    template <int dim>
    class CSL : public LatticeTransitionMatrix<dim>
    /*       */,public Lattice<dim>
    {
        static_assert(dim>0,"dim must be > 0.");
        typedef Eigen::Matrix<  double,dim,1> VectorDimD;
        typedef Eigen::Matrix<long int,dim,1> VectorDimI;
        typedef Eigen::Matrix<double,dim,dim> MatrixDimD;
        typedef Lattice<dim> LatticeType;
        typedef long long int IntValueType;
        typedef Eigen::Matrix<IntValueType,dim,dim> MatrixInt;
        
        /**********************************************************************/
        static MatrixDimD getLatticeBasis(const LatticeTransitionMatrix<dim>& rm,
                                          const LatticeType& A,
                                          const LatticeType& B,
                                          const bool& useRLLL);
        
    public:
        
//        const LatticeType& A;
//        const LatticeType& B;
        
        /**********************************************************************/
        CSL(const LatticeType& A_in,
            const LatticeType& B_in,
            const bool& useRLLL=true) ;
        
        
    };
    
    
} // end namespace
#endif
```


-------------------------------

Updated on 2026-07-28 at 15:02:39 +0000
