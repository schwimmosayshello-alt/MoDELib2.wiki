---

![Diagram](images/structmodel_1_1_glide_plane_actor__inherit__graph.jpg)
title: model::GlidePlaneActor

---

# model::GlidePlaneActor






`#include <GlidePlaneActor.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GlidePlaneActor](structmodel_1_1_glide_plane_actor#function-glideplaneactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer * const ren, [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & defectiveCrystal_in) |
| void | **[updateConfiguration](structmodel_1_1_glide_plane_actor#function-updateconfiguration)**() |
| void | **[computeMeshIntersections](structmodel_1_1_glide_plane_actor#function-computemeshintersections)**() |
| void | **[computeStackingFaults](structmodel_1_1_glide_plane_actor#function-computestackingfaults)**() |

## Public Functions Documentation

### function GlidePlaneActor

```cpp
GlidePlaneActor(
    vtkGenericOpenGLRenderWindow * const renWin,
    vtkRenderer * const ren,
    DefectiveCrystal< 3 > & defectiveCrystal_in
)
```


### function updateConfiguration

```cpp
void updateConfiguration()
```


### function computeMeshIntersections

```cpp
void computeMeshIntersections()
```


### function computeStackingFaults

```cpp
void computeStackingFaults()
```


-------------------------------

Updated on 2026-08-04 at 20:08:53 +0000
