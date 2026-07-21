---
title: Dislocation Edge file

---

# Dislocation Edge file



The structure of a Network is defined by **vertices** connected by **edges**. For a [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md), a vertex is a [DislocationNode](Classes/classmodel_1_1_dislocation_node.md), while an edge is a [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md).

The information necessary to construct all [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md) (s) for the simulation time step N are stored in the file E/E_N.txt (or E/E_N.bin if binary output is selected, see the [Dislocation Dynamics input file](Pages/_d_d_input.md#page-dd-input)). Each line in E/E_N.txt contains the properties of a distinct [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md). The format of each line is: 

```
sourceID sinkID Bx By Bz Nx Ny Nz sourceTfactor sinkTfactor ncID
```

 where

* sourceID is the [StaticID](Classes/classmodel_1_1_static_i_d.md) of the [DislocationNode](Classes/classmodel_1_1_dislocation_node.md) from which the [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md) starts
* sinkID is the [StaticID](Classes/classmodel_1_1_static_i_d.md) of the [DislocationNode](Classes/classmodel_1_1_dislocation_node.md) at which the [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md) ends
* Bx By Bz are the Cartesian coordinates of the Burgers vector of the [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md)
* Nx Ny Nz are the Cartesian coordinates of the [GlidePlane](Classes/structmodel_1_1_glide_plane.md) normal of the [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md)
* sourceTfactor a multiplicative factor (+1 or -1)of the parametric tangent of the source [DislocationNode](Classes/classmodel_1_1_dislocation_node.md)
* sinkTfactor a multiplicative factor (+1 or -1)of the parametric tangent of the sink [DislocationNode](Classes/classmodel_1_1_dislocation_node.md)
* ncID is the [StaticID](Classes/classmodel_1_1_static_i_d.md) of the NetworkComponent to which the [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md) belongs

**Note** that, when writing the initial input file, you only need to assign sourceID, sinkID, Bx, By, and Bz. All other quantities can be set to zero, because they are internally re-computed by the code.

[Dislocation Vertex file](Pages/_d_d_vertex.md#page-dd-vertex)

-------------------------------

Updated on 2026-07-21 at 18:38:12 +0000
