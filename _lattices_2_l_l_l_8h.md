---
title: Lattices/Lattices/LLL.h

---

# Lattices/Lattices/LLL.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::LLL](Classes/classmodel_1_1_l_l_l.md)**  |




## Source code

```cpp
/* This file is part of PIL, the Particle Interaction Library.
 *
 *
 * MODEL is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_LLL_h_
#define model_LLL_h_

#include <cmath>
#include <algorithm> // std::max
#include <utility>   // std::swap
#include <Eigen/Dense>
#include <iostream>
// http://www.arageli.org/download
// https://www.mathworks.com/matlabcentral/fileexchange/49457-lattice-reduction-mimo?focused=3859922&tab=function


namespace model
{
    class LLL
    {
        
        
        
        /**********************************************************************/
        void lll_gram_schmidt_int(const int& k);
        
        /**********************************************************************/
        void lll_size_reduction_int(const int& k,
                                    const int& l);
        
        /**********************************************************************/
        void lll_interchange_int(const int&  k,
                                 const int&  k_max);
        
        Eigen::MatrixXi B;
        Eigen::VectorXi  d;
        Eigen::MatrixXi  H;
        Eigen::MatrixXi  Lambda;
        
        
    public:
        
        template<int m,int n>
        LLL(const Eigen::Matrix<int,m,n>& B_in) ;
    };
    
} // end namespace
#endif
```


-------------------------------

Updated on 2026-07-19 at 19:11:59 +0000
