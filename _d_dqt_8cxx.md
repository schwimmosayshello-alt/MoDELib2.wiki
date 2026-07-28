---
title: DDqt/DDqt.cxx

---

# DDqt/DDqt.cxx



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[main](Files/_d_dqt_8cxx.md#function-main)**(int argc, char * argv[]) |


## Functions Documentation

### function main

```cpp
int main(
    int argc,
    char * argv[]
)
```




## Source code

```cpp
/* This file is part of MODEL, the Mechanics Of Defect Evolution Library.
 *
 * Copyright (C) 2017 by Giacomo Po <gpo@ucla.edu>.
 *
 * model is distributed without any warranty under the
 * GNU General Public License (GPL) v2 <http://www.gnu.org/licenses/>.
 */

#ifdef _MODEL_PYBIND11_ // COMPILED WITH PYBIND11
#include <pybind11/pybind11.h>
#include <pybind11/embed.h>
#endif
#include <QtWidgets/QApplication>
#include <QVTKOpenGLNativeWidget.h>
#include <DDqtMainWindow.h>


int main(int argc, char *argv[])
{
#ifdef _MODEL_PYBIND11_ // COMPILED WITH PYBIND11
    pybind11::scoped_interpreter guard{};
#endif
    QSurfaceFormat::setDefaultFormat(QVTKOpenGLNativeWidget::defaultFormat()); // needed to ensure appropriate OpenGL context is created for VTK rendering.
    QApplication a(argc, argv);
    model::DDqtMainWindow window;
    window.show();
    return a.exec();
}
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000
