---
title: DislocationDynamicsBase/DislocationFieldBase.h

---

# DislocationDynamicsBase/DislocationFieldBase.h



## Namespaces

| Name           |
| -------------- |
| **[model](namespacemodel)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::DislocationFieldBase](structmodel_1_1_dislocation_field_base)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef _model_DislocationFieldBase_h_
#define _model_DislocationFieldBase_h_

#include <Eigen/Dense>

namespace model
{
    
    
    template<int dim>
    struct DislocationFieldBase
    {
        
        inline static  double a=1;
        
        inline static  double a2=1;
        
//        inline static const Eigen::Matrix<double,dim,dim> I=Eigen::Matrix<double,dim,dim>::Identity();
        static void initFromFile(const std::string& fileName);
        
        
    };
    
    
//    template<int dim>
//    double DislocationFieldBase<dim>::a=1.0;
//
//    //! Dislocation core size squared
//    template<int dim>
//    double DislocationFieldBase<dim>::a2=1.0;
//
//    //! Identity matrix
//    template<int dim>
//    const Eigen::Matrix<double,dim,dim> DislocationFieldBase<dim>::I=Eigen::Matrix<double,dim,dim>::Identity();
    
}       // close namespace
#endif
```


-------------------------------

Updated on 2026-08-12 at 15:55:22 +0000
