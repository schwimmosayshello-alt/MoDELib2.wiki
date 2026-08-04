---
title: Dislocation Edge file

---

# Dislocation Edge file



The structure of a Network is defined by **vertices** connected by **edges**. For a [DislocationNetwork](classmodel_1_1_dislocation_network), a vertex is a [DislocationNode](classmodel_1_1_dislocation_node), while an edge is a [DislocationSegment](classmodel_1_1_dislocation_segment).

The information necessary to construct all [DislocationSegment](classmodel_1_1_dislocation_segment) (s) for the simulation time step N are stored in the file E/E_N.txt (or E/E_N.bin if binary output is selected, see the [Dislocation Dynamics input file](_d_d_input#page-dd-input)). Each line in E/E_N.txt contains the properties of a distinct [DislocationSegment](classmodel_1_1_dislocation_segment). The format of each line is: 

```
sourceID sinkID Bx By Bz Nx Ny Nz sourceTfactor sinkTfactor ncID
```

 where

* sourceID is the [StaticID](classmodel_1_1_static_i_d) of the [DislocationNode](classmodel_1_1_dislocation_node) from which the [DislocationSegment](classmodel_1_1_dislocation_segment) starts
* sinkID is the [StaticID](classmodel_1_1_static_i_d) of the [DislocationNode](classmodel_1_1_dislocation_node) at which the [DislocationSegment](classmodel_1_1_dislocation_segment) ends
* Bx By Bz are the Cartesian coordinates of the Burgers vector of the [DislocationSegment](classmodel_1_1_dislocation_segment)
* Nx Ny Nz are the Cartesian coordinates of the [GlidePlane](structmodel_1_1_glide_plane) normal of the [DislocationSegment](classmodel_1_1_dislocation_segment)
* sourceTfactor a multiplicative factor (+1 or -1)of the parametric tangent of the source [DislocationNode](classmodel_1_1_dislocation_node)
* sinkTfactor a multiplicative factor (+1 or -1)of the parametric tangent of the sink [DislocationNode](classmodel_1_1_dislocation_node)
* ncID is the [StaticID](classmodel_1_1_static_i_d) of the NetworkComponent to which the [DislocationSegment](classmodel_1_1_dislocation_segment) belongs

**Note** that, when writing the initial input file, you only need to assign sourceID, sinkID, Bx, By, and Bz. All other quantities can be set to zero, because they are internally re-computed by the code.

[Dislocation Vertex file](_d_d_vertex#page-dd-vertex)

-------------------------------

Updated on 2026-08-04 at 19:38:14 +0000
