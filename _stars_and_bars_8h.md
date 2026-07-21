---
title: Math/StarsAndBars.h

---

# Math/StarsAndBars.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::StarsAndBars](Classes/structmodel_1_1_stars_and_bars.md)**  |
| struct | **[model::StarsAndBars< N, k, k >](Classes/structmodel_1_1_stars_and_bars_3_01_n_00_01k_00_01k_01_4.md)**  |
| struct | **[model::StarsAndBars< N, 0, 0 >](Classes/structmodel_1_1_stars_and_bars_3_01_n_00_010_00_010_01_4.md)**  |
| struct | **[model::StarsAndBars< 1, k, j >](Classes/structmodel_1_1_stars_and_bars_3_011_00_01k_00_01j_01_4.md)**  |
| struct | **[model::StarsAndBars< 1, k, k >](Classes/structmodel_1_1_stars_and_bars_3_011_00_01k_00_01k_01_4.md)**  |
| struct | **[model::StarsAndBars< 1, 0, 0 >](Classes/structmodel_1_1_stars_and_bars_3_011_00_010_00_010_01_4.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_StarsAndBars_H_
#define model_StarsAndBars_H_

#include <Eigen/Dense>
#include <CombinationWithRepetition.h>

namespace model
{
    /**************************************************************************/
    /**************************************************************************/
        template <int N, int k,int j=0>
        struct StarsAndBars
    {
        static_assert(N>0,"N MUST BE >0.");
        static_assert(k>0,"k MUST BE >0.");
        static_assert(j>=0,"j MUST BE >0.");
        static_assert(j<k,"j MUST BE <k.");
        
//        static constexpr int N=_N; // number of positive integers
//        static constexpr int k=_k; // value of the sum of the N integers
//        static constexpr int j=_j; // value of the sum of the N integers
        static constexpr int r1=CombinationWithRepetition<N,k-j-1>::value;
        static constexpr int r2=CombinationWithRepetition<N-1,k-j>::value;
        
        static Eigen::Matrix<int,r1+r2,N> sAb()
        {
            return (Eigen::Matrix<int,r1+r2,N>() << (StarsAndBars<N,k,j+1>::sAb()),
            (Eigen::Matrix<int,N,r2>() <<       Eigen::Matrix<int,1,r2>().Constant(j),
             StarsAndBars<N-1,k-j,0>::sAb().transpose()).finished().transpose()).finished();
        }
        
        };
    
    
    /**************************************************************************/
    /**************************************************************************/
    // End recursion in j at j=k
    template <int N, int k>
        struct StarsAndBars<N,k,k>
    {
        static_assert(N>0,"N MUST BE >0.");
//        static constexpr int N=_N;
//        static constexpr int k=_k;
//        static constexpr int j=_k;
        static constexpr int r=CombinationWithRepetition<N-1,k-k>::value; // this is = 1, since C(n,0)=1
        
        static Eigen::Matrix<int,r,N> sAb()
        {
            Eigen::Matrix<int,r,N> temp;
            temp << k, StarsAndBars<N-1,0,0>::sAb();
            return temp;
        }
        };
    
    /**************************************************************************/
    /**************************************************************************/
    // End recursion in k at k=0, (which implies j=0)
    template <int N>
        struct StarsAndBars<N,0,0>
    {
        static_assert(N>0,"N MUST BE >0.");
//        static constexpr int N=_N;
//        static constexpr int k=0;
//        static constexpr int j=k;
                static constexpr int r=CombinationWithRepetition<N,0>::value; // this is = 1, since C(n,0)=1
        
        static Eigen::Matrix<int,r,N> sAb() // this is an 1xN matrix
        {
            return Eigen::Matrix<int,r,N>::Zero();
        }
        };
    
    /**************************************************************************/
    /**************************************************************************/
    // End recursion in n at n=1
    template <int k,int j>
        struct StarsAndBars<1,k,j>
    {
        static_assert(k>0,"k MUST BE >0.");
//        static constexpr int N=1;
                static constexpr int r=CombinationWithRepetition<1,k-j>::value; // this is = 1, since C(1,k-j)=1
        
        static Eigen::Matrix<int,r,1> sAb() // this is a 1x1 matrix
        {
            return Eigen::Matrix<int,r,1>::Constant(k-j);
        }
    };
    
    /**************************************************************************/
    /**************************************************************************/
    // Template Specialization Case <1,k,k>
    template <int k>
    struct StarsAndBars<1,k,k>
    {
        static_assert(k>0,"k MUST BE >0.");
//        static constexpr int N=1;
//        static constexpr int j=k;
        static constexpr int r=CombinationWithRepetition<1,0>::value; // this is = 1, since C(1,k-j)=1
        
        static Eigen::Matrix<int,r,1> sAb() // this is a 1x1 matrix
        {
            return Eigen::Matrix<int,r,1>::Constant(0);
        }
    };
    
    /**************************************************************************/
    /**************************************************************************/
    // Template Specialization Case <1,0,0>
    template <>
    struct StarsAndBars<1,0,0>
    {        
//        static constexpr int N=1;
//        static constexpr int k=0;
//        static constexpr int j=k;
        static constexpr int r=CombinationWithRepetition<1,0>::value; // this is = 1, since C(1,0)=1
        
        static Eigen::Matrix<int,r,1> sAb() // this is a 1x1 matrix
        {
            return Eigen::Matrix<int,r,1>::Constant(0);
        }
        
        };
}
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:38:12 +0000
