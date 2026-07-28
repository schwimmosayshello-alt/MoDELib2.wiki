---
title: Tools
summary: A collection of tools and utilities for use with MoDELib2. 

---

# Tools



[A](Classes/class_a.md) collection of tools and utilities for use with MoDELib2.

This section contains tools and utility scripts for working with MoDELib2.

For information on DD files, see the following:



* DD_intro
* [Particle Interaction Library (PIL)](Pages/_p_i_l.md#page-pil)
* [Finite Element Method (FEM)](Pages/_f_e_m_intro.md#page-fem-intro)
* [Simplicial Mesh module](Pages/_mesh_intro.md#page-mesh-intro)
* [Numeric Quadrature module](Pages/_quadrature_intro.md#page-quadrature-intro)


# Tests Folder

Within the MoDELib2 files themselves, if you navigate to the folder entitled "tests," you can find an array of Python files that can be executed individually and may prove useful for doing individual tests. In general, to run any of the tests themselves, all you have to do is navigate to the file containing the test, open a terminal in the file, and type in the following: 

```
python3 yourSelectedTest.py
```

 Substituting "yourSelectedTest" with the test you want to run.

For more details on a specific test, feel free to navigate through the following:

* [AnalyticalSolidSolutionCorrelations](Pages/analytical_solid_solution_correlations.md#page-analyticalsolidsolutioncorrelations)
* [dislocationMobility](Pages/dislocation_mobility.md#page-dislocationmobility)
* [gammaSurface](Pages/gamma_surface.md#page-gammasurface)
* [mdSolidSolutionsCorrelations](Pages/md_solid_solutions_correlations.md#page-mdsolidsolutionscorrelations)
* [mdSolidSolutionsNoiseSample](Pages/md_solid_solutions_noise_sample.md#page-mdsolidsolutionsnoisesample)
* [mdStackingFaultCorrelations](Pages/md_stacking_fault_correlations.md#page-mdstackingfaultcorrelations)
* [mdStackingFaultNoiseSample](Pages/md_stacking_fault_noise_sample.md#page-mdstackingfaultnoisesample)
* [periodicFields](Pages/periodic_fields.md#page-periodicfields)


# Miscellaneous

The following are other topics that may be of interest:



* generateInputFiles.py
    * Generates input files for use with MoDELib2 tools. To run it, open a terminal in the folder where you want to generate your input files and type in the following: 

```
python3 generateInputFiles.py
```

* If you are running generateInputFiles.py for the first time, feel free to go here to learn how to modify it from the file itself: "generateInputFiles.py" "generateInputFiles.py source".
* Alternatively, if you wish to edit the files after they have been generated, feel free to use the following page: [generateInputFiles.py](Pages/generate_input_files_docs.md#page-generateinputfiles-docs)

-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
