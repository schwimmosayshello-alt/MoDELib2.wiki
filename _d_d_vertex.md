---
title: Dislocation Vertex file

---

# Dislocation Vertex file



The structure of a Network is defined by **vertices** connected by **edges**. For a [DislocationNetwork](classmodel_1_1_dislocation_network), a vertex is a [DislocationNode](classmodel_1_1_dislocation_node), while an edge is a [DislocationSegment](classmodel_1_1_dislocation_segment).

The information necessary to construct all [DislocationNode](classmodel_1_1_dislocation_node) (s) for the simulation time step N are stored in the file V/V_N.txt (or V/V_N.bin if binary output is selected, see the [Dislocation Dynamics input file](_d_d_input#page-dd-input)). Each line in V/V_N.txt contains the properties of a distinct [DislocationNode](classmodel_1_1_dislocation_node). The format of each line is: 

```
sID Px Py Pz Tx Ty Tz ncID onBND
```

 where

* sID is the [StaticID](classmodel_1_1_static_i_d) of the [DislocationNode](classmodel_1_1_dislocation_node), a self-assigned unique positive integer that labels the node.
* Px Py Pz are the Cartesian coordinates of the position of the [DislocationNode](classmodel_1_1_dislocation_node)
* Tx Ty Tz are the Cartesian coordinates of the parametric tangent of the [DislocationNode](classmodel_1_1_dislocation_node)
* ncID is the [StaticID](classmodel_1_1_static_i_d) of the NetworkComponent to which the [DislocationNode](classmodel_1_1_dislocation_node) belongs
* onBND is a boolean indicating if the DislocaitonNode is on the external mesh boundary (used for postprocessing)

**Note** that, when writing the initial input file, you only need to correctly assign sID, Px, Py, and Pz. All other quantities can be set to zero, because they are internally re-computed by the code.

[Dislocation Edge file](_d_d_edge#page-dd-edge)

-------------------------------

Updated on 2026-08-12 at 16:21:12 +0000
