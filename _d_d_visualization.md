---
title: The Dislocation Dynamics Viewer

---

# The Dislocation Dynamics Viewer



MODEL provides a dedicated viewer to display the output of Dislocation Dynamics simulations. The viewer, based on [OpenGL](http://www.opengl.org) and [GLUT](http://www.opengl.org/resources/libraries/glut/), is extremely portable and should work on most architectures.


# Compiling the viewer

The same Makefile used to compile **DDserial** (or **DDparallel**) is also used to compile the Dislocation Dynamics viewer (DDviewer). To do this simply issue the command: 

```
make viewer
```

 This creates the executable **DDviewer**, which you can run by calling: 

```
./DDviewer
```

**DDviewer** reads the output files produced by **DDserial**(**DDparallel**). In fact, upon lunching the **DDviewer**, your terminal will display the output files available for visualization.


# Visualization Options

![DislocationDynamics/FRsource/jpg/image_0.jpg](images/DislocationDynamics/FRsource/jpg/image_0.jpg)FR source at step 0![DislocationDynamics/FRsource/jpg/image_100.jpg](images/DislocationDynamics/FRsource/jpg/image_100.jpg)FR source at step 100![DislocationDynamics/FRsource/jpg/image_200.jpg](images/DislocationDynamics/FRsource/jpg/image_200.jpg)FR source at step 200![DislocationDynamics/FRsource/jpg/image_300.jpg](images/DislocationDynamics/FRsource/jpg/image_300.jpg)FR source at step 300![DislocationDynamics/FRsource/jpg/image_400.jpg](images/DislocationDynamics/FRsource/jpg/image_400.jpg)FR source at step 400![DislocationDynamics/FRsource/jpg/image_500.jpg](images/DislocationDynamics/FRsource/jpg/image_500.jpg)FR source at step 500

-------------------------------

Updated on 2026-08-12 at 16:16:28 +0000
