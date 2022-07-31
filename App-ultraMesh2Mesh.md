# About the Application

_ultraMesh2Mesh_ generates watertight surface mesh models from non-watertight [polygonal soups](https://en.wikipedia.org/wiki/Polygon_soup). The resulting mesh can be optimized to produce a smooth and continuous surface with high fidelity topology and resonable [tessellation](https://en.wikipedia.org/wiki/Tessellation_(computer_graphics)) as shown in __Figure 1__. 

<figure>
<p align="justify">
  <img width="1000" src="images/apps/microns-neuron-repair.jpeg">
  <br/><strong>Figure 1</strong> Reconstruction of high fidelity surface mesh (right) from an input triangular soup (left). The input mesh represents a pyramidal neuron segmented from layer 2/3 of the mouse visual cortex<sup>1, 2, 3</sup> and is available from a recent dataset by the <a href="https://www.microns-explorer.org">MICrONS Explorer</a>.    
</p>

# Workflow 
The input triangular soup is [rasterized](Mesh-Voxelization#surface-voxelization) into a __binary__ volume grid, where each voxel is represented by a single bit. After the ratserization, the interior of the grid is filled based on slice-based [solid voxelization](Mesh-Voxelization#solid-voxelization). 
The final volume grid is used to reconstruct a coarse mesh based on either [marching cubes or dual marching cubes](Isosurface-Reconstruction). A [Laplacian filter](Mesh-Optimization#surface-smoothing) is applied to this coarse mesh to smooth its surface. 
The smoothed mesh is then [optimized (or adaptively optimized)](Mesh-Optimization#mesh-optimization) to create a high-fidelity mesh with super nice topology and convenient tessellation level. This optimization process might create some self-intersecting triangles along the surface of the mesh depending on its complexity. However, and in a subsequent final stage, the self-intersections are detected and removed to create a two-manifold watertight mesh with zero non-manifold edges and non-manifold vertices and no self-intersecting triangles, i.e. a [watertight mesh](Mesh-Watertightness).     

# Command Line Arguments 

## Input Arguments 

* `--mesh` &nbsp;
        The absolute path to the input mesh. Supported mesh types: .OBJ, .PLY, .STL, .OFF and .H5. 
        The format of the H5 files is specified by the MICrONS Explorer (microns-explorer.org).
        If you wish to integrate your specific format, please contact the corresponding authors.

## Output Arguments 

* `--output-directory` &nbsp; 
        The absolute path of the parent directory where the results (or artefacts) will be generated. 
        Resulting meshes will be created by default in the `meshes` subdirectory. 
        If any of the projection flags are enabled, for example `--project-xy`, the resulting projection will be generated to the `projections` directory. Further details on the structure of the output directory are available in this [page](Output). 

* `--prefix` &nbsp; 
        A file prefix that will be used to label the generated files. 
        If this prefix is not given by the user, the base name of the input file will be considered to label all the output artefacts. 
        For example, if the input mesh name is `neuron-1.obj`, the resulting mesh will be labeled `neuron-1-*.obj`. 
        If a prefix is given, for example `--prefix cortical_neuron`, the resulting mesh will be labeled `cortical_neuron-*.obj`.   

## Voxelization-related Arguments 

* `--resolution` &nbsp; 
        The base resolution of the volume that will be created to voxelize the input mesh. 
        This resolution is set to the largest dimension of the bounding box of the input mesh, while the resolutions of the other dimensions are computed accordingly.
        The default value is __512__.

* `--scaled-resolution` &nbsp;
        If this flag is set, the resolution of the volume (that will be created to voxelize the input mesh) will be computed based on the dimensions of the mesh (in microns) and the `--voxels-per-micron` scale factor.
        For example, if the largest dimension of the input mesh is __100 microns__, and the `--voxels--per-microns` value is __5__, the resolution of the volume will be __500__. 
        The value of the `--resolution` argument is ignored if this flag is set.    

* `--voxels-per-micron` &nbsp; 
        Number of voxels per micron needed to construct the volume grid that will be used to voxelize the input mesh.
        The value of this parameter is only considered if the `--scaled--resolution` flag is set, otherwise the value defined by the `--resolution` argument is used.
        The default value is __3__.  

* `--solid` &nbsp;
        Use solid voxelization to fill the interior of the volume shell created from the rasterization (or surface voxelization) of the input mesh into the created volume grid. 

* `voxelization-axis` &nbsp;
        The axis where the solid voxelization operation will be performed.
        Use one of the following options __[x, y, z, or xyz]__. 
        If you use x or y or z, the voxelization will happen along a single axis, otherwise, using __xyz__ will perform the
        solid voxelization along the three main axes of the volume to avoid filling any loops in the morphology.
        By default, the Z-axis solid voxelization is applied ONLY if the `--solid` flag is set.

* `--bounds-file` &nbsp;
        A file that defines the bounding box or region of interest (ROI) that will be voxelized and meshed.
        This option is used to select a specifc ROI from the space to voxelize. 
        This is a single-line ASCII file that contains pMin and pMax of the ROI in the following format `X_MIN Y_MIN Z_MIN X_MAX Y_MAX Z_MAX`. 

* `--edge-gap` &nbsp;
        Some little extra space (in percentage of the total bounding box the input astrocyte) to avoid edges intersection. The default value is __0.05__.

 ## Volume Projection Arguments 

* `--project-xy` &nbsp; 
        Project the volume along the `Z-axis` and create a gray-scale [PPM image](http://netpbm.sourceforge.net/doc/ppm.html).

* `--project-xz` &nbsp;
        Project the volume along the `Y-axis` and create a gray-scale [PPM image](http://netpbm.sourceforge.net/doc/ppm.html).

* `--project-zy` &nbsp; 
        Project the volume along the `X-axis` and create a gray-scale [PPM image](http://netpbm.sourceforge.net/doc/ppm.html).

* `--project-color-coded` &nbsp;
        Generate color-coded projections of the volume in different colormaps to help the investigation process. 
        Further details on the colormaps are available in this [page](Projections).
## Volume Slicing Arguments (Stacks)

* `--export-stack-xy` &nbsp; 
        Generate an image stack (volume slices) along the `Z-axis` of the volume.

* `--export-stack-xz` &nbsp; 
        Generate an image stack (volume slices) along the `Y-axis` of the volume.

* `--export-stack-zy` &nbsp;
        Generate an image stack (volume slices) along the `X-axis` of the volume.

## Volume Export Arguments

* `--export-bit-volume` &nbsp; 
        Export an Ultraliser-specific bit volume, where each voxel is stored in 1 bit. 
        The header and data are stored in a single file with the extention .UVOL.
        Further details are available in this [page](Ultraliser-Volumes).

* `--export-unsigned-volume` &nbsp; 
        Export an Ultraliser-specific unsigned volume, where each voxel is either in 1, 2, 3 or 4 bytes depending on the type of the volume. 
        The header and data are stored in a single file with the extention .UVOL.
        Further details are available in this [page](Ultraliser-Volumes).

* `--export-raw-volume` &nbsp;
        Export a raw volume, where each voxel is stored in 1 byte.
        The resulting files are: .IMG file (contains data) and .HDR file (meta-data)

* `--export-nrrd-volume` &nbsp;
        Export a [.NRRD](http://teem.sourceforge.net/nrrd/index.html) volume that is compatible with VTK and can be loaded with
        Paraview for visualization purposes.
        The resulting output contains the header and data integrated into a single .NRRD file.

## Volume-grid Mesh Export Arguments 

* `--export-volume-mesh` &nbsp; 
        Export a mesh that represents the volume where each voxel will be a cube.
        The format of the exported mesh(es) is specified by the [Mesh Export Arguments](App-ultraAstroMorpho2Mesh#mesh-export-arguments)

* `--export-volume-bounding-box-mesh` &nbsp;  
        Export a mesh that represents the bounding box of the volume.
        This mesh is primarily used for debugging purposes. 
        The format of the exported mesh(es) is specified by the [Mesh Export Arguments](App-ultraAstroMorpho2Mesh#mesh-export-arguments)

* `--export-volume-grid-mesh` &nbsp; 
        Export a mesh that represents the volumetric grid used to voxelize the mesh.
        This mesh is primarily used for debugging purposes. 
        The format of the exported mesh(es) is specified by the [Mesh Export Arguments](App-ultraAstroMorpho2Mesh#mesh-export-arguments)


## Surface Mesh Reconstruction Arguments 

* `--isosurface-technique` &nbsp; 
        Specify a technique to extract the isosurface from the volume. 
        The options are [mc, dmc] for marching cubes and dual marching cubes respectively. 
        The default technique is __dmc (Dual Marching Cubes)__.

* `--preserve-partitions` &nbsp; 
        Keeps all the partitions (islands) of the mesh if the resulting mesh contains more than one.
        For this specific application, this option is advised __NOT TO BE SET__.

## Surface Mesh Optimization Arguments 

* `--laplacian-iterations` &nbsp; 
        Number of iterations to smooth the reconstructed mesh with Laplacian filter. 
        The default value is __10__.

* `--optimize-mesh` &nbsp; 
        Optimize the reconstructed mesh using the __default__ optimization strategy.

* `--adaptive-optimization` &nbsp; 
        Optimize the reconstructed mesh using the __adaptive__ optimization strategy.

* `--optimization-iterations` &nbsp; 
        Number of iterations to optimize the resulting mesh. The default value is 1.
        __NOTE__: If this value is set to 0, the optimization process will be ignored even if the `--optimize-mesh` flag is set. 

* `--smooth-iterations` &nbsp; 
        Number of iterations to smooth the reconstructed mesh, The default value is __5__.

* `--flat-factor` &nbsp; 
        A factor that is used for the coarseFlat function. The default value is __0.05__.

* `--dense-factor` &nbsp; 
        A factor that is used for the coarseDense function. The default value is __5.0__.

* `--min-dihedral-angle` &nbsp; 
        The required minimum dihedral angle. The default value is __0.1__.

## Mesh Scaling Arguments 

* `--x-scale` &nbsp; 
        Scaling factor for the mesh along the X-axis, The default value is __1.0__.

* `--y-scale` &nbsp; 
        Scaling factor for the mesh along the Y-axis. The default value is __1.0__.

* `--z-scale` &nbsp; 
        Scaling factor for the mesh along the Z-axis. The default value is __1.0__.

## Mesh Export Arguments 

* `--export-obj-mesh` &nbsp; 
        Export the resulting mesh(es) to Wavefront object format ([.OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file)).

* `--export-ply-mesh` &nbsp; 
        Export the resulting mesh(es) to the Stanford triangle format ([.PLY](https://en.wikipedia.org/wiki/PLY_(file_format))).

* `--export-off-mesh` &nbsp; 
        Export the resulting mesh(es) to the object file format ([.OFF](https://en.wikipedia.org/wiki/OFF_(file_format))).

* `--export-stl-mesh` &nbsp; 
        Export the resulting mesh(es) to the  stereolithography CAD format ([.STL](https://en.wikipedia.org/wiki/STL_(file_format))).

* `--ignore-marching-cubes-mesh` &nbsp; 
        If this flag is set, the mesh reconstructed with the marching cubes algorithm will be ignored and will NOT be written to disk.
        Setting this flag speeds up the process to create the final watertight mesh.
        Further details are available at this [page](Mesh-Export).

* `--ignore-laplacian-mesh` &nbsp; 
        If this flag is set, the mesh resulting from the application of the
        Laplacian operator will be ignored and will NOT be written to disk.
        Setting this flag speeds up the process to create the final watertight mesh.
        Further details are available at this [page](Mesh-Export).

* `--ignore-optimized-mesh` &nbsp; 
        If this flag is set, the optimized mesh will NOT be written to disk.
        Setting this flag speeds up the process to create the final watertight mesh.
        Further details are available at this [page](Mesh-Export).

* `--export-at-origin` &nbsp; 
        Export the astrocyte mesh at the origin, where the center of the bounding box will be located at the origin O(0, 0, 0).
        
## Statistical Analysis Arguments 

* `--stats` &nbsp; 
        Write the statistics of the input and resulting meshes/volumes/morphologies.
        Further details are available in this [page](Statisticak-Analysis).

* `--dists` &nbsp; 
        Write the statistical distributions of the input and resulting meshes/volumes/morphologies.
        Further details are available in this [page](Statisticak-Analysis).

## Processing Arguments

* `--threads` &nbsp;
        Number of threads used to process the parallel chunks in the code. 
        If this value is set to __0__, all the cores available in the system will be used.
        The default value is __0__.

# Examples

In this [page](Examples-ultraMesh2Mesh), we provide a list of examples to demonstrate how to use _ultraMesh2Mesh_. 


# References 

1. Binary and analog variation of synapses between cortical pyramidal neurons.
Dorkenwald, S., Turner, N.L., Macrina, T., Lee, K., Lu, R., Wu, J., Bodor, A.L., Bleckert, A.A., Brittain, D., Kemnitz, N., et al. (2019).  bioRxiv 2019.12.29.890319; doi: https://doi.org/10.1101/2019.12.29.890319

2. Structure and function of axo-axonic inhibition
Schneider-Mizell, C. Bodor, A.L., Collman, F.  Brittain,D. Bleckert, AA, Dorkenwald, S., Turner N.L. Macrina, T.  Lee, K. Lu, R.  Wu, J. et al.  eLife 2021;10:e73783 DOI: 10.7554/eLife.73783

3. Reconstruction of neocortex: Organelles, compartments, cells, circuits, and activity
Nicholas L. Turner*, Thomas Macrina*, J. Alexander Bae*, Runzhe Yang*, Alyssa M. Wilson*, Casey Schneider-Mizell*, Kisuk Lee1*, Ran Lu*, Jingpeng Wu*, Agnes L. Bodor*, Adam A. Bleckert*, Derrick Brittain*, Emmanouil Froudarakis*, Sven Dorkenwald*, Forrest Collman*, Nico Kemnitz* et al.
Cell, Volume 185, Issue 6, 2022, Pages 1082-1100.e24, https://doi.org/10.1016/j.cell.2022.01.023.

4. [MICrONS Explorer: A virtual observatory of the cortex](https://www.microns-explorer.org/). Seung Lab - Princeton University, Brain-map.org - Allen Institute for Brain Science, Tolias Lab - Baylor College of Medicine and IARPA Microns.
