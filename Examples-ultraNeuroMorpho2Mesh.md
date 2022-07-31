# About the Application

[_ultraNeuroMorpho2Mesh_](App-ultraNeuroMorpho2Mesh) reconstructs high fidelity and geometrically realistic __two manifold watertight__ surface mesh models of neurons from their input morphology skeletons.
In this page, we will present a few examples that demonstrate how to use the application.

[_ultraNeuroMorpho2Mesh_](App-ultraNeuroMorpho2Mesh) creates the same artefacts created by [_ultraMesh2Mesh_](App-ultraMesh2Mesh); the only difference is the input data source. While [_ultraMesh2Mesh_](App-ultraMesh2Mesh) takes non-watertight input meshes, [_ultraNeuroMorpho2Mesh_](App-ultraNeuroMorpho2Mesh) takes input neuronal morphologies in .SWC and .H5 file formats. Therefore, we strongly recommend to review the [examples of _ultraMesh2Mesh_](Examples-ultraMesh2Mesh) to have a complete understanding of how to use the application the best possible way.        

# Example 1 

## Description

This minimal example takes an .SWC neuronal morphology and produces a corresponding watertight mesh. 

## Command Line 

The following command takes the absolute path of an input morphology, defined by the argument `--morphology`, and creates an [.OBJ mesh](https://en.wikipedia.org/wiki/Wavefront_.obj_file) (with the same prefix) in the __meshes__ directory that is created in the __output directory__ given by the user by the argument `--output-directory`.   

```
ultraNeuroMorpho2Mesh --morphology ultraNeuroMorpho2Mesh/input/neuron-1.swc --output-directory ultraNeuroMorpho2Mesh/example-1 --export-obj-mesh --ignore-marching-cubes-mesh --ignore-laplacian-mesh
```

## Input & Output Data

The input morphology `neuron-1.swc` is a spatially modified clone of an original morphology of a hippocampal pyramidal neuron that is publicly available on [NeuroMorpho.Org](https://neuromorpho.org/neuron_info.jsp?neuron_name=KO-1-DIV-TTb) (__Cell Name: KO-1-DIV-TTb__). the morphology editing is performed using the [Morphology Editing Toolbox in NeuroMorphoVis](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Morphology-Editing). The input morphology is available in the directory `examples/ultraNeuroMorpho2Mesh/input/neuron-1.swc`. The previous command creates a watertight mesh `neuron-1-watertight.obj` corresponding to the input morphology to the `meshes` subdirectory. A side-by-side comparison between the input morphology (left) and the generated mesh (right) is shown in the following image. 

<figure>
<p align="center">
  <img width="800" src="images/examples/neuron-1-morphology-and-mesh.jpeg">
</p>

## Notes 

1. The intermediate meshes are normally used for comparative analysis and error measurements. It is always advisable NOT to save them to disk using the suppression flags `--ignore-marching-cubes-mesh --ignore-laplacian-mesh`.   

2. The thin branches in the morphology are slightly dilated in the mesh. This is becuase the volume used to voxelize the input morphology has by default a resolution of __512__. Increasing the resolution using the argument `--resolution NUMBER` or using the `--scaled-resolution` flag with 5 microns per voxel `--voxels-per-micron 5` will eliminate this problem.  

3. The previous [command](#command-line) uses - by default - surface voxelization to __only__ reconstruct the output mesh. Applying the isosurface reconstruction algorithm (either marching cubes or dual marching cubes) to the volume shell created with surface voxelization leads to generate a mesh with multiple partitions. To avoid this problem, it is always advisable to use  __solid voxelization__ using the `--solid` flag. In the image below, we highlight in a side-by-side comparison the meshes resulting without (light green) and with (light blue) solid voxelization using transparency rendering. 

4. The resulting mesh is __watertight__, but it is not optimized. To optimize the mesh, use the `--optimize-mesh` flag to apply uniform optimization or `--optimize-adaptively` to apply adaptive optimization.  

5. The soma shape is computed using a physically-plausible approach using the Finite-element method (FEM). 

<figure>
<p align="center">
  <img width="800" src="images/examples/neuron-1-surface-voxelization.jpeg">
  <img width="800" src="images/examples/neuron-1-solid-voxelization.jpeg">
</p>

 

# Example 2 

## Description 

In this example, we address all the [notes](#notes) in the previous one and create an optimized mesh of `neuron-2.swc`. 

## Command Line 

```shell 
ultraNeuroMorpho2Mesh --morphology ultraNeuroMorpho2Mesh/input/neuron-1.swc --output-directory ultraNeuroMorpho2Mesh/example-2 --export-obj-mesh --ignore-marching-cubes-mesh --ignore-laplacian-mesh --ignore-optimized-mesh --project-xy --scaled-resolution --voxels-per-micron 7 --solid --optimize-mesh --optimization-iterations 10 --laplacian-iterations 20 
```

# Input & Output Data 

<figure>
<p align="center">
  <img width="800" src="images/examples/neuron-1-example-1.jpeg">
  <img width="800" src="images/examples/neuron-1-example-2.jpeg">
</p>

# Example 3 

## Description 

Neurons have different types of neurites or branches: axons, basal and apical dendrites. In certain situations, we would like to highlight a part of the morphology at a specific branching order or completely omit other branches, for example omitting the axons due to their limited significance in reaction-diffusion simulations. We implemented a feature allowing the user to specificy the maximum branching order of a given neuron morphology to mesh. 
This is addressed using the following arguments: `--axon-branch-order NUMBER `, `--basal-branch-order NUMBER ` and `--apical-branch-order NUMBER `.  

## Command Line 

The following commands reconstruct multiple neuronal meshes with the respective branching orders __3__, __5__, __7__ and __9__.

```shell 
for i in 3 5 7 9; 
do  ultraNeuroMorpho2Mesh --morphology ultraNeuroMorpho2Mesh/input/neuron-3.swc --output-directory ultraNeuroMorpho2Mesh/example-3 --export-obj-mesh --ignore-marching-cubes-mesh --ignore-laplacian-mesh --ignore-optimized-mesh --project-xy --scaled-resolution --voxels-per-micron 3 --solid --optimize-mesh --optimization-iterations 10 --laplacian-iterations 15 --basal-branch-order $i --apical-branch-order $i --prefix branch-order_$i; done
```

## Input & Output Data 

| #   | Maximum Branching Order | Projection | 
| :- | :-: | :-: | 
| 1 | 3 | <img width="800" src="images/examples/branch-order_3-projection-xy.jpeg"> | 
| 2 | 5 | <img width="800" src="images/examples/branch-order_5-projection-xy.jpeg"> | 
| 3 | 7 | <img width="800" src="images/examples/branch-order_7-projection-xy.jpeg"> | 
| 4 | 9 | <img width="800" src="images/examples/branch-order_9-projection-xy.jpeg"> | 

# Example 4 

## Description 

In certain cases, reconstructed morphologies have sampling artifacts, i.e. registering samples with very tiny radii (almost __zero__). These zero-radius samples can cause severe mesh reconstruction artifacts and can potentially lead to dettaching branches from the final mesh. Therefore, we have added a feature with which users can specify the minimum sample radius in the morphology using the `--min-sample-radius NUMBER` option.  

## Command Line 

The following command reconstruct multiple neuronal meshes taking into account different values for the minimum sample radius __0.1__, __0.5__ and __1.0__. 

```bash 
for i in 0.1 0.5 1.0; 
do ultraNeuroMorpho2Mesh --morphology ultraNeuroMorpho2Mesh/input/neuron-1.swc --output-directory ultraNeuroMorpho2Mesh/example-4 --export-obj-mesh --ignore-marching-cubes-mesh --ignore-laplacian-mesh --project-xy --min-sample-radius --stats $i; done
```

## Input & Output Data 

| #   | Minimum Sample Radius | Projection | 
| :- | :-: | :-: | 
| 1 | 0.1 microns | <img width="600" src="images/examples/min-radius_0.1-projection-xy.jpeg"> | 
| 2 | 0.5 microns | <img width="600" src="images/examples/min-radius_0.5-projection-xy.jpeg"> | 
| 3 | 1.0 microns | <img width="600" src="images/examples/min-radius_1.0-projection-xy.jpeg"> | 


## Notes

1. The default value of the argument `--min-sample-radius` is __0.05 microns__. This value has been set based on discussions with the experts. 

2. The quantitative analysis of the input morphology `neuron-1.swc` is shown below. The minimum sample radius is verified to be __0.07 microns__, while the maximum sample radius is __0.43 microns__. Using values greater than the maximum sample radius like 0.5 and 1.0 microns is only for demonstrative purposes. But in reality, this value must be set very carefully to avoid any misleading results if the generated meshes are used in reaction-diffusion simulations.  

``` bash
    Morphology Stats. [ neuron-1 ] 
    
        * Bounding Box:         | [154.72287, 160.52518, 58.35493] 
        * pMin:                 | [-100.22283, -109.95874, -22.06759] 
        * pMax:                 | [54.50004, 50.56643, 36.28735] 
        * Number Samples        | 371 
        * Number Sections       | 32 
        * Number Segments       | 365 
        * Morphology Length     | 724.551453 
        * Surface Area          | 1979.219849² 
        * Volume                | 644.346985³ 
        * Distributions: 
        * Samples Radii         | [Min.: 0.07000, Max.: 1.87500, Avg.: 0.43155] 
        * Segments Lengths      | [Min.: 0.14000, Max.: 11.86742, Avg.: 2.34398] 
        * Sections Lengths      | [Min.: 0.38897, Max.: 80.50992, Avg.: 22.64223] 
        * Segments Surf. Areas  | [Min.: 1.90918, Max.: 18.95555, Avg.: 9.96011] 
        * Sections Surf. Areas  | [Min.: 2.31174, Max.: 218.69467, Avg.: 61.85062] 
        * Segments Volumes      | [Min.: 0.15705, Max.: 10.69837, Avg.: 3.41087] 
        * Sections Volumes      | [Min.: 0.14950, Max.: 90.11069, Avg.: 20.13584] 
```


