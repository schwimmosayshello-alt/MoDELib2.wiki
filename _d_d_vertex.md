---
title: Dislocation Vertex file

---

# Dislocation Vertex file



The structure of a Network is defined by **vertices** connected by **edges**. For a [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md), a vertex is a [DislocationNode](Classes/classmodel_1_1_dislocation_node.md), while an edge is a [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md).

The information necessary to construct all [DislocationNode](Classes/classmodel_1_1_dislocation_node.md) (s) for the simulation time step N are stored in the file V/V_N.txt (or V/V_N.bin if binary output is selected, see the [Dislocation Dynamics input file](Pages/_d_d_input.md#page-dd-input)). Each line in V/V_N.txt contains the properties of a distinct [DislocationNode](Classes/classmodel_1_1_dislocation_node.md). The format of each line is: 

```
sID Px Py Pz Tx Ty Tz ncID onBND
```

 where

* sID is the [StaticID](Classes/classmodel_1_1_static_i_d.md) of the [DislocationNode](Classes/classmodel_1_1_dislocation_node.md), a self-assigned unique positive integer that labels the node.
* Px Py Pz are the Cartesian coordinates of the position of the [DislocationNode](Classes/classmodel_1_1_dislocation_node.md)
* Tx Ty Tz are the Cartesian coordinates of the parametric tangent of the [DislocationNode](Classes/classmodel_1_1_dislocation_node.md)
* ncID is the [StaticID](Classes/classmodel_1_1_static_i_d.md) of the NetworkComponent to which the [DislocationNode](Classes/classmodel_1_1_dislocation_node.md) belongs
* onBND is a boolean indicating if the DislocaitonNode is on the external mesh boundary (used for postprocessing)

**Note** that, when writing the initial input file, you only need to correctly assign sID, Px, Py, and Pz. All other quantities can be set to zero, because they are internally re-computed by the code.

[Dislocation Edge file](Pages/_d_d_edge.md#page-dd-edge)

-------------------------------

Updated on 2026-07-21 at 19:11:22 +0000
