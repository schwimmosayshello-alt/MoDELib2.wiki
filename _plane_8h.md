---
title: Geometry/Plane.h

---

# Geometry/Plane.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[model::LocalToGlobal](Classes/structmodel_1_1_local_to_global.md)**  |
| struct | **[model::LocalToGlobal< 1 >](Classes/structmodel_1_1_local_to_global_3_011_01_4.md)**  |
| struct | **[model::LocalToGlobal< 2 >](Classes/structmodel_1_1_local_to_global_3_012_01_4.md)**  |
| struct | **[model::LocalToGlobal< 3 >](Classes/structmodel_1_1_local_to_global_3_013_01_4.md)**  |
| struct | **[model::Plane](Classes/structmodel_1_1_plane.md)**  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifndef model_Plane_H_
#define model_Plane_H_

#include <cfloat>
#include <tuple>
//#include <map>
#include <Eigen/Dense>
#include <iostream>


namespace model
{
    template <int dim>
    struct LocalToGlobal
    {
//        typedef Eigen::Matrix<double,dim,dim> MatrixDim;
    };

    template <>
    struct LocalToGlobal<1>
    {
        static constexpr int dim=1;
        typedef Eigen::Matrix<double,dim,1> VectorDim;
        typedef Eigen::Matrix<double,dim,dim> MatrixDim;
        static MatrixDim getL2G(const VectorDim& );
    };

    template <>
    struct LocalToGlobal<2>
    {
        static constexpr int dim=2;
        typedef Eigen::Matrix<double,dim,1> VectorDim;
        typedef Eigen::Matrix<double,dim,dim> MatrixDim;
        static MatrixDim getL2G(VectorDim z);
    };

    template <>
    struct LocalToGlobal<3>
    {
        static constexpr int dim=3;
        typedef Eigen::Matrix<double,dim,1> VectorDim;
        typedef Eigen::Matrix<double,dim,dim> MatrixDim;
        static MatrixDim getL2G(VectorDim z);
    };
    
    template <int dim>
    struct Plane
    {
        typedef Eigen::Matrix<double,dim,1> VectorDim;
        typedef Eigen::Matrix<double,dim-1,1> VectorLowerDim;
        typedef Eigen::Matrix<double,dim,dim> MatrixDim;

        const VectorDim P;
        const VectorDim unitNormal;
        const MatrixDim L2G;

        Plane(const VectorDim& p,const VectorDim& n);
        bool contains(const VectorDim& P0) const;
        bool isAbove(const VectorDim& P0) const;
        bool isBelow(const VectorDim& P0) const;
        VectorDim snapToPlane(const VectorDim& P0) const;
        double distanceTo(const VectorDim& P0) const;
        double signedDistanceTo(const VectorDim& P0) const;
        VectorLowerDim localPosition(const VectorDim& point) const;
        VectorDim globalPosition(const VectorLowerDim& point) const;
        VectorLowerDim localDirection(const VectorDim& dir) const;
        VectorDim globalDirection(const VectorLowerDim& dir) const;
        static MatrixDim getL2G(const VectorDim& z);
    };
}
#endif
```


-------------------------------

Updated on 2026-07-21 at 19:07:56 +0000
