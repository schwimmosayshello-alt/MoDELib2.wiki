---
title: MPI/MPIcout.h

---

# MPI/MPIcout.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::MPIcout](Classes/structmodel_1_1_m_p_icout.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MODEL is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_MPIcout_h_
#define model_MPIcout_h_

#include <iostream>

#ifdef _MODEL_MPI_
#include <mpi.h>
#include <ModelMPIbase.h>
#endif

namespace model
{
    
    struct MPIcout
    {
        typedef std::basic_ostream<char, std::char_traits<char> > StlEndl_IO;
        // define StlEndl as a pointer-to-function taking and returning a reference to StlEndl_IO
        typedef StlEndl_IO& (*StlEndl)(StlEndl_IO&);
        
        
        /**********************************************************************/
        MPIcout(const MPIcout&) :
        /* base init*/ os(std::cout)
        {
        }
        
        /**********************************************************************/
        MPIcout& operator=(const MPIcout&)
        {
            return *this;
        }
        
        
        std::ostream& os;
        
    public:
        /**********************************************************************/
        MPIcout() :
        /* base init*/ os(std::cout)
        {
        }
        
        /**********************************************************************/
        template<typename T>
        MPIcout& operator<<(const T& t)
        {
#ifdef _MODEL_MPI_
            
            if (ModelMPIbase::mpiRank()==0)
            {
                os<<t;
            }
#else
            os<<t;
#endif
            return *this;
        }
        
        /**********************************************************************/
        MPIcout& operator<<(StlEndl manip)
        {
#ifdef _MODEL_MPI_
            if(ModelMPIbase::mpiRank()==0)
            {
                manip(os);
            }
#else
            manip(os);
            
#endif
            return *this;
        }
        
    };
    
    // declare object cout
    static MPIcout cout;
    
} // end namespace
#endif
```


-------------------------------

Updated on 2026-07-21 at 18:38:12 +0000
