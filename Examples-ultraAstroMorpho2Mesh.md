# About the Application

[_ultraAstroMorpho2Mesh_](App-ultraAstroMorpho2Mesh) reconstructs __two-manifold watertight__ surface mesh models of astroglial cells from their input morphology skeletons that are either stored in [__SWC__](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html) or __H5__ file formats.
In this page, we will provide some examples that would demonstrate how to use the application. 


# Example 1 

## Description 

This example creates a __continuous__,  __optimized__, __two-manifold__ and __watertight__ surface mesh of a synthetic astroglial morphology that contains two endfeet. It uses the default packing algorithm (__polyline packing__), where the interior volume of every polyline in the morphology is voxelized to reconstruct the surface of the final mesh.

## Command Line 

```bash
ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/astrocyte-1.h5 \
    --output-directory ultraAstroMorpho2Mesh/example-1 \
    --export-stl-mesh \
    --project-xy --project-zy --project-xz \
    --scaled-resolution --voxels-per-micron 5 \
    --adaptive-optimization --laplacian-iterations 25 \
    --isosurface-technique mc \
    --ignore-marching-cubes-mesh --ignore-laplacian-mesh --ignore-optimized-mesh
```

## Input & Output Data 

The previous command takes __H5__ morphology file `astrocyte-1.h5` of an astroglial cell that was synthesized based on a recent pipeline[<sup>1</sup>](#references) introduced by the [Blue Brain Project](https://www.epfl.ch/research/domains/bluebrain/). 
The output is a corresponding watertight mesh in __STL__ format `astrocyte-1.stl` (located in the `meshes` subdirectory). 
This mesh can be used directly to create a volumetric (or tetrahedral) mesh to perform a reaction-diffusion simulation in the [STEPs simulator](https://www.frontiersin.org/articles/10.3389/neuro.11.015.2009/full). To create this tetrahedral mesh, we used [TetGen](https://en.wikipedia.org/wiki/TetGen) with the following command: 

```bash
tetgen -pYqaVBFI ultraAstroMorpho2Mesh/example-1/meshes/astrocyte-1-watertight.stl 
```

The resulting volumetric mesh is created in the `tetrahedral` subdirectory.

A comparison between the input morphology (including the endfeet in green - on the left) and the generated mesh (on the right) is shown in the __Figure 1__. The inbetween image is a transparency-rendering of the input morphology to reveal its complexity and different components.

<figure>
<p align="center">
  <img width="1000" src="images/examples/astrocyte-1_comparison.jpeg">
  <br/><strong>Figure 1</strong> Visual comparison between the input morphology and generated mesh of <strong>astrocyte-1</strong>. 
</p>

We also used the projection flags `--project-xy --project-zy --project-xz` to create the three principal projections of the intermediat volume (a rasterization of the input morphology) to validate the structure with the transparent rendering (middle in __Figure 1__). 
 The three projections `astrocyte-1-projection-xy.ppm`, `astrocyte-1-projection-yz.ppm` and `astrocyte-1-projection-xz.ppm` are generated in the `projections` subdirectory. These projections are shown below in __Table 1__.  

| XY | XZ | YZ |
| :-: | :-: | :-: |
| <img width="1000" src="images/examples/astrocyte-1_15_vpm-projection-xy.jpeg"> | <img width="1000" src="images/examples/astrocyte-1_15_vpm-projection-xz.jpeg"> | <img width="1000" src="images/examples/astrocyte-1_15_vpm-projection-yz.jpeg"> | 
<p align="justify"><strong>Table 1</strong> Orthographic projections of the intermediate volume resulting from rasterizing the input morphology skeleton <strong>astrocyte-1.h5</strong>. Note that the volume is created using surface rastrization only and this why we can clearly observe the intersections between the different sections in the morphology.</p>

## Notes

1. This application particularly uses __surface voxelization__ only. It is always advisable to avoid using __solid voxelization__, i.e. adding the `--solid` flag when using [_ultraAstroMorpho2Mesh_](App-ultraAstroMorpho2Mesh).   

2. The current version of the application must use the __marching cubes__ algorithm for isosurface reconstruction, i.e. `--isosurface-technique mc`. The __dual marching cubes__ algorithm does not work. 

3. Unlike neurons, astrocytes are star-shaped cells with compact sizes, i.e. low spatial extent. Therefore, it is __relatively__ safe to use high values for the __Laplacian__ iterations to maximize smoothing the surface of the resulting meshes. This is why we use 25 iterations in this example `--laplacian-iterations 25`.   

# Example 2

## Description 

This example creates a __watertight__ surface mesh of a biologically reconstructed astroglial morphology (stored in __SWC__ format) that __does not contain any endfeet patches__. This morphology is available from the [NeuroMorpho.Org](https://neuromorpho.org/neuron_info.jsp?neuron_name=CeA_Astrocyte_10_051) database. Typically, __SWC__ astroglial cells are similar in their structure to neurons; the soma and arborizations are described, but the endfeet are not present.
Note that this morphology does not even have an approximate or symbolic description of the soma (as shown in __Figure 2__, on the left). The command line in this example is similar to the previous one; the only difference is the missing cellular components of the input morphology. 

## Command Line 

```bash
ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/astrocyte-2.swc \
    --output-directory ultraAstroMorpho2Mesh/example-2 \
    --export-stl-mesh \
    --project-xy --project-zy --project-xz \
    --scaled-resolution --voxels-per-micron 15 \
    --adaptive-optimization --laplacian-iterations 25 \
    --isosurface-technique mc \
    --ignore-marching-cubes-mesh --ignore-laplacian-mesh --ignore-optimized-mesh
```

## Input & Output Data   

<figure>
<p align="justify">
  <img width="1000" src="images/examples/astrocyte-2-morphology-and-mesh-example-2.jpeg">
  <br/><strong>Figure 2</strong> Visual comparison between the input morphology and generated mesh of <strong>astrocyte-2</strong>.
  Note that the input morphology (in <strong>SWC</strong> format) does not have any endfeet, nor a symbolic sphere representing the soma.
  The missing soma caused a sharp edge in the center of the generated mesh (see <strong>Figure 3</strong> ), nevertheless the mesh is watertight and its surface is continuous and does not contain any holes or gaps. 
</p>

| XY | XZ | YZ |
| :-: | :-: | :-: |
| <img width="1000" src="images/examples/astrocyte-2-projection-xy.jpeg"> | <img width="1000" src="images/examples/astrocyte-2-projection-xz.jpeg"> | <img width="1000" src="images/examples/astrocyte-2-projection-yz.jpeg"> | 
<p align="justify"><strong>Table 2</strong> Orthographic projections of the intermediate volumes used to rasterize the input morphology <strong>astrocyte-2.swc</strong>.
This example used the polyline packing algorithm to rasterize the input morphology into the volume grid, and this is why we can obviously notice the intersections between the different sections in the morphology.    
</p>

## Notes 

1. The missing soma caused a sharp edge in the center of the generated mesh (<strong>Figure 3</strong> ), nevertheless the mesh is watertight and its surface is continuous and does not contain any holes or gaps. This artifact is resolved using other packing algorithms as shown in [Examples 3](#example-3) and [4](#example-4).

<figure>
<p align="center">
  <img width="300" src="images/examples/astrocyte-polylines-issue.jpeg">
    <img width="300" src="images/examples/astrocyte-2-polylines-issue-wireframe.jpeg">
  <br/><strong>Figure 3</strong> The <strong>polyline</strong> packing algorithm is not well suited to mesh astrocytes (or neurons) with missing soma description.

# Example 3 

## Description 

This example uses an effective packing algorithm that is much more robust than the default __polyline__ algorithm used in the previous example. This packing technique allows to reconstruct a fully smooth and continuous surface around the somatic region even if the soma description was missing in the morphology file, where this has been the case in `astrocyte-2.swc` as shown earlier in __Figure 2__. 

## Command Line 

The only difference between the command line in the previous example and this one is the application of the __polylines with sphere packing algoritm__ using the following argument `--packing-algorithm polylines-with-spheres`.  

```bash
ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/astrocyte-2.swc \
    --output-directory ultraAstroMorpho2Mesh/example-3 \
    --export-stl-mesh \
    --project-xy --project-zy --project-xz \
    --scaled-resolution --voxels-per-micron 15 \
    --adaptive-optimization --laplacian-iterations 25 \
    --isosurface-technique mc \
    --ignore-marching-cubes-mesh --ignore-laplacian-mesh --ignore-optimized-mesh \
    --packing-algorithm polylines-with-spheres
```

## Input & Output Data 

The same __SWC__ astrocyte morphology used in the previous algorithm `astrocyte-2.swc` is used in this example. The resulting mesh (shown in __Figure 4__) is generated to the `meshes` directory. 

<figure>
<p align="justify">
  <img width="1000" src="images/examples/astrocyte-2-morphology-and-mesh-example-3.jpeg">
  <br/><strong>Figure 4</strong> Visual comparison between the input morphology and generated mesh of <strong>astrocyte-2</strong> using the <strong>polyline and spheres packing algorithm</strong>. 
</p>

Moreover, the orthographic projections (in __Table 3__) are generated to the `projections` subdirectory.

| XY | XZ | YZ |
| :-: | :-: | :-: |
| <img width="1000" src="images/examples/astrocyte-2-sphere-projection-xy.jpeg"> | <img width="1000" src="images/examples/astrocyte-2-sphere-projection-xz.jpeg"> | <img width="1000" src="images/examples/astrocyte-2-sphere-projection-yz.jpeg"> |
<p align="justify"><strong>Table 3</strong> Orthographic projections of the intermediate volumes used to rasterize the input morphology <strong>astrocyte-2.swc</strong>.
This example used the <strong>polyline with spheres packing algorithm</strong> to rasterize the input morphology into the volume grid, and this is why we can obviously notice the rasterized spheress along the junctions between the different sections.
</p>


<figure>
<p align="center">
  <img width="300" src="images/examples/astrocyte-2-polylines-with-spheres.jpeg">
    <img width="300" src="images/examples/astrocyte-2-polylines-with-spheres-wireframe.jpeg">
  <br/><strong>Figure 5</strong> The <strong>polyline with sphere</strong> packing algorithm is capable of reconstructing a continuous surface mesh with no sharp edges, unlike the <strong>polyline</strong> packing algorithm (shown in <strong>Figure 3</strong>). 
</p>

# Example 4 

## Description 

This example uses another effective packing algorithm that is also more robust and efficient than the default __polyline__ algorithm used in [Example 2](#example-2). This packing technique is based on __signed distance field (SDF)__; it allows to reconstruct a fully smooth and continuous surface around the somatic region even if the soma description was missing in the morphology file. 

## Command Line 

The only difference between the command line in the previous example and this one is the application of the __SDF packing algoritm__ using the following argument `--packing-algorithm sdf`.  

```bash
ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/astrocyte-2.swc \
    --output-directory ultraAstroMorpho2Mesh/example-4 \
    --export-stl-mesh \
    --project-xy --project-zy --project-xz \
    --scaled-resolution --voxels-per-micron 15 \
    --adaptive-optimization --laplacian-iterations 25 \
    --isosurface-technique mc \
    --ignore-marching-cubes-mesh --ignore-laplacian-mesh --ignore-optimized-mesh \
    --packing-algorithm sdf
```

## Input & Output Data 

The same __SWC__ astrocyte morphology used in [Examples 2](#example-2) and [3](#example-3) is used in this example. The resulting mesh (shown in __Figure 6__) is generated to the `meshes` directory. 

<figure>
<p align="justify">
  <img width="1000" src="images/examples/astrocyte-2-morphology-and-mesh-example-4.jpeg">
  <br/><strong>Figure 6</strong> 
  Visual comparison between the input morphology and generated mesh of <strong>astrocyte-2</strong> using the <strong>SDF packing algorithm</strong>. 
</p>


| XY | XZ | YZ |
| :-: | :-: | :-: |
| <img width="1000" src="images/examples/astrocyte-2-sdf-projection-xy.jpeg"> | <img width="1000" src="images/examples/astrocyte-2-sdf-projection-xz.jpeg"> | <img width="1000" src="images/examples/astrocyte-2-sdf-projection-yz.jpeg"> |
<p align="center"><strong>Table 4</strong> Orthographic projections of the intermediate volumes used to rasterize the input morphology <strong>astrocyte-2.swc</strong>.
This example used the SDF packing algorithm to rasterize the input morphology into the volume grid.
</p>



## Notes

1. The SDF packing algorithm is relatively faster than the other packing techniques and is recommended to use when the morphology skeleton is incomplete. 

2. The projections in __Table 4__ did not use __solid__ voxelization. It is only the effect of using SDF.  


--- 

# References 

1. ZISIS, Eleftherios, KELLER, Daniel, KANARI, Lida, et al. __Digital reconstruction of the neuro-glia-vascular architecture__. Cerebral Cortex, 2021, vol. 31, no 12, p. 5686-5703. 

