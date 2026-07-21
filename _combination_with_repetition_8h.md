---
title: Math/CombinationWithRepetition.h

---

# Math/CombinationWithRepetition.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::CombinationWithRepetition](Classes/structmodel_1_1_combination_with_repetition.md)**  |
| struct | **[model::CombinationWithRepetition< 1, k >](Classes/structmodel_1_1_combination_with_repetition_3_011_00_01k_01_4.md)**  |
| struct | **[model::CombinationWithRepetition< _N, 1 >](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_011_01_4.md)**  |
| struct | **[model::CombinationWithRepetition< 1, 1 >](Classes/structmodel_1_1_combination_with_repetition_3_011_00_011_01_4.md)**  |
| struct | **[model::CombinationWithRepetition< _N, 0 >](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_010_01_4.md)**  |
| struct | **[model::CombinationWithRepetition< 1, 0 >](Classes/structmodel_1_1_combination_with_repetition_3_011_00_010_01_4.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the 
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_CombinationWithRepetition_H_
#define model_CombinationWithRepetition_H_

#include <Eigen/Dense>
#include <CTM.h>

namespace model
{
    
    /**************************************************************************/
    /**************************************************************************/
        template <int _N, int _k>
        struct CombinationWithRepetition
    {
        static constexpr int N=_N;
        static constexpr int k=_k;
        static_assert(N>0,"N MUST BE >0.");
        static_assert(k>0,"k MUST BE >0.");
        static constexpr int value=CTM::binomial(N+k-1,k);
      
        
        template <typename T>
        static Eigen::Matrix<T,value,k> combine(const Eigen::Matrix<T,1,N>& pool)
        {
            Eigen::Matrix<T,value,k> temp;
//            // Use Pascal rule to fill the combinations: bin(N,k) = bin(n-1,k-1) + bin(n-1,k)
            temp<<(Eigen::Matrix<T,k,CTM::binomial(N+k-2,k-1)>() <<     Eigen::Matrix<T,1,CTM::binomial(N+k-2,k-1)>().Constant(pool(0)),
                    CombinationWithRepetition<N,k-1>::template combine<T>(pool).transpose()).finished().transpose(),
                    CombinationWithRepetition<N-1,k>::template combine<T>(pool.template segment<N-1>(1));
            
            return temp;
            
        }
        
        };
    
    /**************************************************************************/
    /**************************************************************************/
    // End recursion in n at n=1
    template <int k>
        struct CombinationWithRepetition<1,k>
    {        
        
        static_assert(k>0,"k MUST BE >0.");
        static constexpr int N=1;
                static constexpr int value=CTM::binomial(N+k-1,k);
        
        
        template <typename T>
        static Eigen::Matrix<T,value,k> combine(const Eigen::Matrix<T,1,N>& pool)
        {
            return Eigen::Matrix<T,value,k>::Constant(pool(N-1));
        }
        
        };

    /**************************************************************************/
    /**************************************************************************/
    // End recursion in k at k=1
    template <int _N>
        struct CombinationWithRepetition<_N,1>
    {
                
        static constexpr int N=_N;
        static_assert(N>0,"N MUST BE >0.");
        static constexpr int k=1;
                static constexpr int value=CTM::binomial(N+k-1,k);
        
        template <typename T>
        static Eigen::Matrix<T,value,k> combine(const Eigen::Matrix<T,1,N>& pool)
        {
            return pool;            
        }
        
        };
    
    /**************************************************************************/
    /**************************************************************************/
    // Case N=1, k=1
    template <>
        struct CombinationWithRepetition<1,1>
    {
        static constexpr int N=1;
        static constexpr int k=1;
                static constexpr int value=CTM::binomial(N+k-1,k);
        
        template <typename T>
        static Eigen::Matrix<T,value,k> combine(const Eigen::Matrix<T,1,N>& pool)
        {
            return pool;
        }
        
        };
    
    /**************************************************************************/
    /**************************************************************************/
    // Case k=0
    template <int _N>
        struct CombinationWithRepetition<_N,0>
    {
        static constexpr int N=_N;
        static_assert(N>0,"N MUST BE >0.");
        static constexpr int k=0;
                static constexpr int value=CTM::binomial(N+k-1,k);
        
//        template <typename T>
//        static Eigen::Matrix<T,value,k> combine(const Eigen::Matrix<T,1,N>& pool)
//        {/*!@param[in] pool a row vector of N values
//          */
//            return pool;
//        }
        
        };
    
    /**************************************************************************/
    /**************************************************************************/
    // Case N=1, k=0
    template <>
        struct CombinationWithRepetition<1,0>
    {
        
        static constexpr int N=1;
//        static_assert(N>0,"N MUST BE >0.");
        static constexpr int k=0;
                static constexpr int value=CTM::binomial(N+k-1,k);
        
        //        template <typename T>
        //        static Eigen::Matrix<T,value,k> combine(const Eigen::Matrix<T,1,N>& pool)
        //        {/*!@param[in] pool a row vector of N values
        //          */
        //            return pool;
        //        }
        
        };

}
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:38:12 +0000
