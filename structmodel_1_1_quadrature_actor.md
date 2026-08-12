---

![Diagram](images/structmodel_1_1_quadrature_actor__inherit__graph.jpg)
title: model::QuadratureActor

---

# model::QuadratureActor






`#include <QuadratureActor.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[QuadratureActor](structmodel_1_1_quadrature_actor#function-quadratureactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer * const ren, const [Polycrystal](classmodel_1_1_polycrystal)< 3 > & poly, const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & traitsIO) |
| void | **[updateConfiguration](structmodel_1_1_quadrature_actor#function-updateconfiguration)**(const [DDauxIO](structmodel_1_1_d_daux_i_o)< 3 > & auxIO) |

## Public Functions Documentation

### function QuadratureActor

```cpp
QuadratureActor(
    vtkGenericOpenGLRenderWindow * const renWin,
    vtkRenderer * const ren,
    const Polycrystal< 3 > & poly,
    const DDtraitsIO & traitsIO
)
```


### function updateConfiguration

```cpp
void updateConfiguration(
    const DDauxIO< 3 > & auxIO
)
```


-------------------------------

Updated on 2026-08-12 at 16:21:11 +0000
