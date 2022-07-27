# About the Application

[_ultraVessMorpho2Mesh_](App-ultraVessMorpho2Mesh) reconstructs __multi-partitioned and two-manifold watertight__ surface mesh models of vascular networks from their input graphs (morphology skeletons). The application takes input morphologies in [.SWC](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html), [.VMV]() and .H5 formats.  

# Example Datasets 

1. Sample datasets provided in _Ultraliser_ ([link]()).

2. Datasets provided by Pablo Blinder. 

3. Datasets provided by the BraVA database. 

# Optimum Command Line 

Due to the huge list of command line options provided with the application, we recommend using the following command line for optimum results based on our experience.

```bash
 ultraAstroMorpho2Mesh --morphology < PATH_TO_MORPHOLOGY_FILE > --output-directory < OUTPUT_DIRECTORY > \
    --export-obj-mesh --auto-parameters 
```

The `--auto-parameters` option allows the application to analyze the input morphology skeleton to provide the optimum values of the reconstruction parameters without manual intervention from the user. Nevertheless, experienced users can find other (or better) values that can be further optimum for their specific applications. 

This option affects the following parameters: 
1. The voxelization resolution, which is then computed based on the radius of the __smallest sample__ in the morphology. Note that there is an initial pre-processing function to verify the structural aspects of the morphology including the detection of zero-radii samples and adjusting them. 

2. Using `--auto-parameters` automatically sets the __solid voxelization__ flag `--solid` and uses __3-way solid voxelization__ `--voxelization-axis xyz`. 

3. The number of iterations of the Laplacian kernel, in which we can maximize smoothing the surface of the resulting mesh without detaching any fine branches from the reconstructed mesh after the optimization procedure. 

4. The optimization parameters including the number of optimization iterations and the optimization factors. 

5. All the intermediate meshes (marching cubes, laplacian and optimization) are not written to disk to save storage. 

# Example 1 

## Description 

## Command Line 

```bash
 ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/vessels-1.vmv \
    --output-directory ultraAstroMorpho2Mesh/example-1 \
    --export-obj-mesh
```
## Input & Output Data 

This example uses a [VMV](https://github.com/BlueBrain/VessMorphoVis/wiki/File-Formats#vmv-file-format) dataset `vessels-1.vmv` and produces a __multi-partitioned watertight__ output mesh in the `meshes` subdirectory. Since we did not use the supression flags, the `vessels-1-dmc.obj` and `vessels-1-laplacian.obj` are written to disk. A side by side comparison between the input morphology and the resulting mesh is shown in the image below.

<figure>
<p align="center">
  <img width="800" src="images/examples/vessels-1-morpho-and-mesh.jpeg">
</p>

## Notes 

1. This example is minimalistic. It is only intended to demonstrate how the application works. 

2. The resulting mesh is __watertight__, but is not __optimized__. The surface is a little bit smoothed using the Laplacian operator, however, the mesh still contains noisy structures. This will be addressed in the following examples. 

3. The resulting mesh has multiple partitions. 

4. Partitions inside ! 

--- 

# Example 2 

## Description 

This example addresses the limitations of the previous one including: optimizing the surface and topology of the resulting watertight mesh, not writing the intermediate meshes to disk. It also projects the morphology along the XY, XZ and ZY planes to visualize its structure.  

## Command Line 

```bash
 ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/vessels-1.vmv \
    --output-directory ultraAstroMorpho2Mesh/example-2 \
    --export-obj-mesh \
    --project-xy --project-xz --project-zy \
    --laplacian-iterations 15 --adaptive-optimization \ 
```

## Input & Output Data 



## Notes 


# Example 3 

```

ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/vessels-1.vmv \
    --output-directory ultraAstroMorpho2Mesh/example-2 \
    --export-obj-mesh \
    --project-xy --project-xz --project-zy \
    --laplacian-iterations 15 --adaptive-optimization \
    --preserve-partitions  

```




# Example 4 


```
ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/vessels-1.vmv \
    --output-directory ultraAstroMorpho2Mesh/example-2 \
    --export-obj-mesh \
    --project-xy --project-xz --project-zy \
    --laplacian-iterations 15 --adaptive-optimization \ 
    --preserve-partitions \
    --solid 

```

# Example 5


Find some dataset with loop and makes an issue 

```
ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/vessels-1.vmv \
    --output-directory ultraAstroMorpho2Mesh/example-2 \
    --export-obj-mesh \
    --project-xy --project-xz --project-zy \
    --laplacian-iterations 15 --adaptive-optimization \ 
    --preserve-partitions \
    --solid --voxelization-axis xyz

```



--- 

# Example 4

## Description 

Using the command `--auto-parameters`
## Command Line 

```bash
 ultraAstroMorpho2Mesh \
    --morphology ultraAstroMorpho2Mesh/input/1.h5 \
    --output-directory ultraAstroMorpho2Mesh/example-1 \
    --export-obj-mesh --auto-parameters
```
## Input & Output Data 

## Notes 

