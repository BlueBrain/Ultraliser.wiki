# About

_Ultraliser_ uses surface and solid voxelization [1, 2] to create large-scale volumes, with which we can reconstruct watertight surface meshes from non-watertight input meshes. In certain cases, we project the content of the intermediate volume grid along any of the axis to visualize its content and relate the results to the resulting mesh that is reconstructed at the final stage of the pipeline. 

## Gray-scale Projections 
The current version of _Ultraliser_ has support to export [PPM images](http://netpbm.sourceforge.net/doc/ppm.html) along the XY, XZ and ZY directions using the following command line arguments:

* ```--project-xy``` &nbsp;
    Adding this argument to the command line will project the volume along the Z-axis and create a gray-scale [PPM image](http://netpbm.sourceforge.net/doc/ppm.html).

* ```--project-xz``` &nbsp;
    Adding this argument to the command line will project the volume along the Y-axis and create a gray-scale [PPM image](http://netpbm.sourceforge.net/doc/ppm.html).

* ```--project-zy``` &nbsp;
    Adding this argument to the command line will project the volume along the X-axis and create a gray-scale [PPM image](http://netpbm.sourceforge.net/doc/ppm.html).


<p align="center">

| Projection Plane | Projection Axis | Surface Voxelization | Solid Voxelization | 
| :-: | :-: | :-: | :-: |
| XY | Z | <img width="400" src="images/projections/surface/neurons-surface-projection-xy.jpg"> | <img width="400" src="images/projections/solid/neurons-solid-projection-xy.jpg"> | 
| ZY | X | <img width="400" src="images/projections/surface/neurons-surface-projection-yz.jpg"> | <img width="400" src="images/projections/solid/neurons-solid-projection-yz.jpg"> | 
| XZ | Y | <img width="400" src="images/projections/surface/neurons-surface-projection-xz.jpg"> | <img width="400" src="images/projections/solid/neurons-solid-projection-xz.jpg"> | 

</p> 

## Color-coded Projections 
_Ultraliser_ has support to create color-coded projections in different colormaps using the command line argument ```--project-color-coded```. The colormaps are all inspired from [matplotlib](https://matplotlib.org/stable/tutorials/colors/colormaps.html).
When the ```--project-color-coded``` option is added to the command line, each requested projections will be generated with the following colormaps:


<p align="center">

| Colormap | XY Projection Image (Solid Voxelization) | 
| :-: | :--: | 
| VIRIDIS | <img width="400" src="images/projections/color-coded/neuron-projection-xy-VIRIDIS.jpg">|
| PLASMA  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PLASMA.jpg">|
| INFERNO | <img width="400" src="images/projections/color-coded/neuron-projection-xy-INFERNO.jpg">|  
| MAGMA | <img width="400" src="images/projections/color-coded/neuron-projection-xy-MAGMA.jpg">| 
| CIVIDIS | <img width="400" src="images/projections/color-coded/neuron-projection-xy-CIVIDIS.jpg">| 
| GREYS  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GREYS.jpg">|
| PURPLES  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PURPLES.jpg">|
| BLUES  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-BLUES.jpg">|
| GREENS  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GREENS.jpg">|
| ORANGES  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-ORANGES.jpg">|
| REDS  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-REDS.jpg">|
| YLORBR  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-YLORBR.jpg">|
| YLORRD  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-YLORRD.jpg">|
| ORRD  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-ORRD.jpg">|
| PURD  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PURD.jpg">|
| RDPU  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-RDPU.jpg">|
| BUPU  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-BUPU.jpg">|
| GNBU  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GNBU.jpg">|
| PUBU  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PUBU.jpg">|
| YLGNBU  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-YLGNBU.jpg">|
| PUBUGN  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PUBUGN.jpg">|
| BUGN  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-BUGN.jpg">|
| YLGN  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-YLGN.jpg">|
| BINARY  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-BINARY.jpg">|
| GIST_YARG  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GIST_YARG.jpg">|
| GIST_GRAY  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GIST_GRAY.jpg">|
| GRAY  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GRAY.jpg">|
| BONE  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-BONE.jpg">|
| PINK  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PINK.jpg">|
| SPRING  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-SPRING.jpg">|
| SUMMER  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-SUMMER.jpg">|
| AUTUMN  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-AUTUMN.jpg">|
| WINTER  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-WINTER.jpg">|
| COOL  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-COOL.jpg">|
| WISTIA  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-WISTIA.jpg">|
| HOT  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-HOT.jpg">|
| AFMHOT  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-AFMHOT.jpg">|
| GIST_HEAT  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GIST_HEAT.jpg">|
| COPPER  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-COPPER.jpg">|
| PIYG  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PIYG.jpg">|
| PRGN  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PRGN.jpg">|
| BRBG  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-BRBG.jpg">|
| PUOR  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PUOR.jpg">|
| RDGY  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-RDGY.jpg">|
| RDBU  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-RDBU.jpg">|
| RDYLBU  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-RDYLBU.jpg">|
| RDYLGN  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-RDYLGN.jpg">|
| SPECTRAL  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-SPECTRAL.jpg">|
| COOLWARM  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-COOLWARM.jpg">|
| BWR  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-BWR.jpg">|
| SEISMIC  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-SEISMIC.jpg">|
| TWILIGHT  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-TWILIGHT.jpg">|
| TWILIGHT_SHIFTED  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-TWILIGHT_SHIFTED.jpg">|
| HSV  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-HSV.jpg">|
| PASTEL1  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PASTEL1.jpg">|
| PASTEL2  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PASTEL2.jpg">|
| PAIRED  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PAIRED.jpg">|
| ACCENT  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-ACCENT.jpg">|
| DARK2  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-DARK2.jpg">|
| SET1  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-SET1.jpg">|
| SET2  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-SET2.jpg">|
| SET3  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-SET3.jpg">|
| TAB10  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-TAB10.jpg">|
| TAB20  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-TAB20.jpg">|
| TAB20B  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-TAB20B.jpg">|
| TAB20C  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-TAB20C.jpg">|
| FLAG  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-FLAG.jpg">|
| PRISM  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-PRISM.jpg">|
| OCEAN  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-OCEAN.jpg">|
| GIST_EARTH  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GIST_EARTH.jpg">|
| TERRAIN  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-TERRAIN.jpg">|
| GIST_STERN  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GIST_STERN.jpg">|
| GNUPLOT  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GNUPLOT.jpg">|
| GNUPLOT2  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GNUPLOT2.jpg">|
| CMRMAP  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-CMRMAP.jpg">|
| CUBEHELIX  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-CUBEHELIX.jpg">|
| BRG  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-BRG.jpg">|
| GIST_RAINBOW  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GIST_RAINBOW.jpg">|
| RAINBOW  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-RAINBOW.jpg">|
| JET  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-JET.jpg">|
| NIPY_SPECTRAL  | <img width="400" src="images/projections/color-coded/neuron-projection-xy-NIPY_SPECTRAL.jpg">|
| GIST_NCAR | <img width="400" src="images/projections/color-coded/neuron-projection-xy-GIST_NCAR.jpg">|

</p>

The resulting projections will be generated to the ```projections``` folder within the user-define output directory. The suffix of each projection will indicate the name of the colormap used to create the projection. 

If the base name of the input data or its prefix (defined by ```--prefix``` argument) for example is called neuron, and if the following projection flags are set in the command line ```--project-xy --project-zy --project-xz ```, then the following images will be created in the ```projections``` subdirectory : 

```
output  
|
+--> projections
|  |
|  +--> neuron-projection-xy.ppm 
|  |
|  +--> neuron-projection-yz.ppm
|  |
|  +--> neuron-projection-xz.ppm
```

If the ```--project-color-coded``` flag is set, then and for every projection, a new image will be created having the following prefix ```neuron-xy-COLORMAP.ppm```, ```neuron-zy-COLORMAP.ppm```, and ```neuron-xz-COLORMAP.ppm```. Note that __all__ the colormaps will be created.  

# References 

[1] Schwarz, Michael, and Hans-Peter Seidel. Fast parallel surface and solid voxelization on GPUs.  ACM transactions on graphics (TOG) 29.6 (2010): 1-10.

[2] Abdellah, Marwan, et al.  Reconstruction and visualization of large-scale volumetric models of neocortical circuits for physically-plausible in silico optical studies.  BMC bioinformatics 18.10 (2017): 39-50.



