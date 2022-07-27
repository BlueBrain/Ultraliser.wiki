# About the Application

_ultraVolume2Mesh_ reconstructs a __two-manifold watertight__ mesh model from an input volume based on a user-defined iso-value that defines a continuous surface in the given volume (see __Figure 1__). The core of this application uses any of the iso-surface extraction algorithms that are implemented in _Ultraliser_: either the marching cubes (MC) or the advanced dual marching cubes (DMC). Further details on the isosurface extraction algorithms are provided in this [page](Isosurface-Reconstruction).

<figure>
<p align="justify">
  <img width="1000" src="images/apps/volume-to-mesh.jpeg">
  <br/><strong>Figure 1</strong> Reconstruction of an optimized watertight mesh (right in wireframe blue) of a head dataset from its corresponding 8-bit volume. 
  This mesh has been generated after applying Laplacian filteration and mesh optimization to the the mesh in the middle (in orange). 
  Note that the resulting mesh is reconstructed by using an iso-range (50 - 100) to build this surface. 
</p>

# Principal Input Data 

_ultraVolume2Mesh_ takes input volumes in several file formats including:

1. Raw volumes stored in 8-, 16-, 32- and 64-bit binary files with .HDR/.IMG formats. The meta-data is stored in the .HDR file while the raw binary data is stored in the .IMG file. Raw volumes can be seamlessly read in [Paraview](https://www.paraview.org). 

2. [Ultraliser-based volume files](Ultraliser-Volumes) in .UVOL with 1-, 8-, 16-, 32- and 64-bit content. The meta-data and data are all stored in the .UVOL file. 

3. [NRRD volumes](http://teem.sourceforge.net/nrrd/format.html) (with compressions). Support to this format depends on the compilation of the __NRRD reader__ with _Ultraliser_.

Further details on the supported file formats are provided in this [page](File-Formats#input-volumes).

# Command Line Arguments 

## Input Arguments 

* `--volume` &nbsp;
        The absolute path to the input volume.
        Supported file types are __.HDR__, __.NRRD__ and __.UVOL__.

* `--iso-option` &nbsp;
        The `--iso-option` can be one of the following options: [(value), values, min, max, range, nonzero].
    + If `--iso-option=value` is selected, the value is defined by the option `--iso-value=[VALUE]`. 
    + If `--iso-option=values` is selected, the values are loaded from a given ASCII file as a space-separated list of values. The ASCII file is given using the option `--iso-values-file=[ISO_VALUES_FILE]`. Note that the values don't have to be a continuous range.
    + If `--iso-option=min` is selected, all the range above or equal to a given value will be used to segment the volume. The minimum value is defined by the option `--min-value=[VALUE]`.
    + If `--iso-option=max` is selected, all the range below or equal to a given value will be used to segment the volume. The maximum value is defined by the option `--max-value=[VALUE]`.
    + If the `--iso-option=range` is selected, then all the values between two values will be used to segment the volume. The minimum and maximum values will be defined by the options `--min-value=[VALUE]` and `--max-value=[VALUE]`.
    + If the `--iso-option=nonzero` is selected, then all the non-zero voxels will be used to calculate the iso-volume.

* `--iso-value` &nbsp;
        The iso-value where the volume will get segmented. 
        The default is __1__.

* `--min-value` &nbsp;
        The minimum value used to segment the volume. 
        The default is __1__.

* `--max-value` &nbsp;
        The maximum value used to segment the volume. 
        The default value is __255__.

* `--isovalues-file` &nbsp;
        A file containing a list of values that will be used to define the surface of the volume to be extracted.

## Output Arguments 

* `--output-directory` &nbsp; 
        The absolute path of the parent directory where the results (or artifacts) will be generated. 
        Resulting volumes will be created by default in the `volumes` subdirectory. 
        If any of the projection flags are enabled, for example `--project-xy`, the resulting projection will be generated to the `projections` directory. Further details on the structure of the output directory are available in this [page](Output). 

* `--prefix` &nbsp; 
        A file prefix that will be used to label the generated files. 
        If this prefix is not given by the user, the base name of the input file will be considered to label all the output artifacts. 
        For example, if the input volume name is `neuron.nrrd`, the resulting mesh should be labeled `neuron-*.obj`. 
        If a prefix is given, for example `--prefix cortical_neuron`, the resulting volume will be labeled `cortical_neuron-*.obj`.   

* `--write-histogram`  &nbsp;
        Write the histogram of the volume into a text file.

## Volume Filling Arguments

> Note that the input data is a volume grid. Nevertheless, we can apply the solid voxelization kernel on this volume in case we need to fill the interior of its structure to reconstruct a better mesh. 

* `--solid` &nbsp;
        Use solid voxelization to fill the interior of the input volume grid, if exists. 

* `voxelization-axis` &nbsp;
        The axis where the solid voxelization operation will be performed.
        Use one of the following options __[x, y, z, or xyz]__. 
        If you use x or y or z, the voxelization will happen along a single axis, otherwise, using __xyz__ will perform the
        solid voxelization along the three main axes of the volume to avoid filling any loops in the morphology.
        By default, the Z-axis solid voxelization is applied ONLY if the `--solid` flag is set.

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
        The resulting stack will be in [.TIFF](https://fr.wikipedia.org/wiki/Tagged_Image_File_Format) format. 

* `--export-stack-xz` &nbsp; 
        Generate an image stack (volume slices) along the `Y-axis` of the volume.
        The resulting stack will be in [.TIFF](https://fr.wikipedia.org/wiki/Tagged_Image_File_Format) format. 

* `--export-stack-zy` &nbsp;
        Generate an image stack (volume slices) along the `X-axis` of the volume.
        The resulting stack will be in [.TIFF](https://fr.wikipedia.org/wiki/Tagged_Image_File_Format) format. 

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

## Statistical Analysis Arguments 

* `--stats` &nbsp; 
        Write the statistics of the input and resulting meshes/volumes/morphologies.
        Further details are available in this [page](Statistical-Analysis).

* `--dists` &nbsp; 
        Write the statistical distributions of the input and resulting meshes/volumes/morphologies.
        Further details are available in this [page](Statistical-Analysis).

## Execution Arguments 
 
* `--threads` &nbsp;
        Number of threads used to process the parallel chunks in the code. 
        If this value is set to __0__, all the cores available in the system will be used.
        The default value is __0__.

# Examples

In this [page](Examples-ultraVolume2Mesh), we provide a list of examples to demonstrate how to use _ultraVolume2Mesh_. 

