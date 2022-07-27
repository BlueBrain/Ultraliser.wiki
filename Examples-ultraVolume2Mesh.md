# About the Application

[_ultraVolume2Mesh_](App-ultraVolume2Mesh) reconstructs a __watertight__ surface mesh from a input volume based on a user-defined iso-value, which defines a surface shell in the given volume. The core of this application uses the iso-surface extraction algorithms implemented in _Ultraliser_: either the marching cubes (MC) or the advanced dual marching cubes (DMC) algorithms. Further details on the isosurface extraction algorithms are [available](Isosurface-Reconstruction). 

In this page, we will present a few examples that demonstrate how to use the [_ultraVolume2Mesh_](App-ultraVolume2Mesh) to build smooth and optimized surface meshes from input volumes.

## Notes 

1. This application works only with __bit volumes__ (which store every voxel in a single bit, i.e. empty or full voxel) and __single channel grayscale volumes__ (which store every voxel in 8, 16, 32 or 64 bits). Multi-channel volumes are not supported by the current version.

2. If the input is a __bit volume__, the [iso-surface parameters](App-ultraVolume2Mesh#input-arguments) are ignored by the application.

# Example 1 

## Description 

This example reconstructs two watertight meshes using two different iso-ranges: __10 - 210__ and __120 - 260__. It uses __3-way solid__ voxelization to fill the interior of the volume to reduce the floating mesh partitions and improve the reconstruction quality.  

## Command Line 

The commands used in this example are as follows:

```bash
ultraVolume2Mesh \
    --volume ultraVolume2Mesh/input/chest/chest.hdr --output-directory ultraVolume2Mesh/example-1 \
    --project-xy --project-zy --project-xz --solid --voxelization-axis xyz \
    --adaptive-optimization --laplacian-iterations 15 \
    --iso-option range --min-value 120 --max-value 260 --prefix 120_260 \
    --export-obj-mesh \
    --ignore-marching-cubes-mesh --ignore-laplacian-mesh --ignore-optimized-mesh
```

```bash
ultraVolume2Mesh \
    --volume ultraVolume2Mesh/input/chest/chest.hdr --output-directory ultraVolume2Mesh/example-1 \
    --project-xy --project-zy --project-xz --solid --voxelization-axis xyz \
    --adaptive-optimization --laplacian-iterations 15 \
    --iso-option range --min-value 10 --max-value 210 --prefix 10_210 \
    --export-obj-mesh \
    --ignore-marching-cubes-mesh --ignore-laplacian-mesh --ignore-optimized-mesh
```

## Input & Output Data 

The input volume `chest` is an 8-bit .HDR/.IMG volume. The volume type and dimensions are defined in the ASCII file `chest.hdr`, while the raw data is defined in the `chest.img` file. To differentiate between the artifacts of the two commands, we set the prefix with the range of each command: `--prefix 10_210` and `--prefix 120_60`. 
The resulting meshes are generated in the `meshes` subdirectory, while the projections are generated in the `projections` subdirectory. __Table 1__ demonstrates a side-by-side comparison between the reconstructed meshes and projections of each iso-range. 

| Iso Range | 10 - 210 | 120 - 260 | 
| :-: | :-: | :-: |
| <strong>Mesh</strong> | <img width="1000" src="images/examples/chest_10-260.jpeg"> | <img width="1000" src="images/examples/chest_120-260.jpeg"> |
| <strong>XZ Projection</strong> | <img width="1000" src="images/examples/10_260-projection-xz.jpeg">   | <img width="1000" src="images/examples/120_210-projection-xz.jpeg">  |
<p align="center"><strong>Table 1</strong>
</p>

---

<p align="center">
	Copyright © 2022 - Blue Brain Project / Ecole Polytechnique Fédérale de Lausanne (EPFL)</br>
</p>
<p align="center">
	<img src="https://github.com/BlueBrain/NeuroMorphoVis/wiki/images/logos/epfl-logo.png" width=200>
</p>



