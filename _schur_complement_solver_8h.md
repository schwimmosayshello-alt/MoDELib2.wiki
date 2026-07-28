---
title: Math/SchurComplementSolver.h

---

# Math/SchurComplementSolver.h



## Namespaces

| Name           |
| -------------- |
| **[model](Namespaces/namespacemodel.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[model::SchurComplementSolver](Classes/classmodel_1_1_schur_complement_solver.md)** <br>Solves the system of equations in block-form:  |




## Source code

```cpp
/* This file is part of MoDELib, the Mechanics Of Defects Evolution Library.
 *
 *
 * MoDELib is distributed without any warranty under the 
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */


#ifndef model_SchurComplementSolver_H_
#define model_SchurComplementSolver_H_

#include <assert.h>
#include <Eigen/Dense>

namespace model {
        
        class SchurComplementSolver  {
        
        
        /* constructor ********************************************************/
        void checkDecomposition() const {
            switch (llt.info()) {
                case Eigen::Success:
                    break;
                    
                case Eigen::NumericalIssue:
                    assert(0 && "SchurComplementSolver found Eigen::NumericalIssue.");
                    break;
                    
                case Eigen::NoConvergence:
                    assert(0 && "SchurComplementSolver found Eigen::NoConvergence.");
                    break;
                    
                case Eigen::InvalidInput:
                    assert(0 && "SchurComplementSolver found Eigen::InvalidInput.");
                    break;
                    
                default:
                    assert(0 && "SchurComplementSolver failed.");
                    break;
            }        
        }
        
        public:
                const Eigen::LLT<Eigen::MatrixXd> llt;
                
                const Eigen::PartialPivLU<Eigen::MatrixXd> pplu;
                
        Eigen::VectorXd L;
                
        Eigen::VectorXd X;
                
        /* constructor with Fp ************************************************/
                SchurComplementSolver(const Eigen::MatrixXd& KQQ, 
        /*                 */ const Eigen::MatrixXd& KPQ, 
                /*                 */ const Eigen::VectorXd& Fq,  
        /*                 */ const Eigen::VectorXd& Fp) : 
        /* init list                                    */ llt(KQQ), 
                /* init list                                    */ pplu(KPQ*llt.solve(KPQ.transpose())){
            checkDecomposition();
            //solve(KPQ,Fq,Fp);
            L=pplu.solve(KPQ*llt.solve(Fq)-Fp);
            X=llt.solve(Fq-KPQ.transpose()*L);
                }
        
        /* constructor without Fp *********************************************/
                SchurComplementSolver(const Eigen::MatrixXd& KQQ, 
        /*                 */ const Eigen::MatrixXd& KPQ, 
        /*                 */ const Eigen::VectorXd&  Fq) : 
        /* init list                                     */ llt(KQQ), 
                /* init list                                     */ pplu(KPQ*llt.solve(KPQ.transpose())){
            checkDecomposition();
            //solve(KPQ,Fq);
            L=pplu.solve(KPQ*llt.solve(Fq));
            X=llt.solve(Fq-KPQ.transpose()*L);
                }
        
//        /* constructor without Fp *********************************************/
//              SchurComplementSolver(const Eigen::MatrixXd& KQQ, 
//        /*                 */ const Eigen::MatrixXd& KPQ) : 
//        /* init list                                     */ llt(KQQ), 
//              /* init list                                     */ pplu(KPQ*llt.solve(KPQ.transpose())){
//            checkDecomposition();
//              }

        
//        /* constructor without Fp *********************************************/
//              void solve(const Eigen::VectorXd& Fq) {
//            L=pplu.solve(KPQ*llt.solve(Fq));
//            X=llt.solve(Fq-KPQ.transpose()*L);
//              }
//            
//        /* constructor without Fp *********************************************/
//        void solve(const Eigen::VectorXd& KPQ, const Eigen::VectorXd& Fq, const Eigen::VectorXd& Fp) {
//                L=pplu.solve(KPQ*llt.solve(Fq)-Fp);
//                X=llt.solve(Fq-KPQ.transpose()*L);
//        }

        

                
        };
        
} // namespace model
#endif
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
