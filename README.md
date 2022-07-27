# UltraliserDocumentation

## Features

+ Reconstruction of optimized and watertight triangular mesh models from input triangular soups. 
+ Reconstruction of large scale volumetric models from input mesh models (that are not neccessiraly watertight). 
+ Reconstruction of neuronal mesh models from input morphological skeletons in .SWC and .H5 file formats. 
+ Reconstruction of astrocytic mesh models from input morphological sksletons in .H5 file format. 
+ Reconstruction of multi-partitioned vascular mesh models from large scale vascular graphs in .H5 and .VMV file formats. 
+ Reconstruction of watertight mesh models from input .TIFF stacks.
+ Reconstruction of watertight mesh models from input volumes in .NRRD file formats. 
+ Performing morphological analysis of neuronal and vascular morphologies.  
+ Performing detailed mesh analysis. 

## Code 
_Ultraliser_ is developed in C++. The code is parallelized based on OpenMP. 

### Dependencies 
* [OpenMP](https://en.wikipedia.org/wiki/OpenMP), a multi-threading library for parallel processing on multi-core CPUs. 
* [libTIFF](http://www.libtiff.org/), which gives support for the Tag Image File Format (TIFF), a widely used format for storing image data.
* [libhdf5](https://support.hdfgroup.org/HDF5/doc/cpplus_RM/index.html), or the Hierarchical Data Format 5 (HDF5) library for stroring data.

## Installation 
_NeuroMorphoVis_ can be installed to a user-specified directory from a Unix (Linux or macOSX) terminal. Installation procedures are available in this [page](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Installation).  


# License 
_Ultraliser_ is available to download and use under the GNU General Public License, version 3 ([GPL](https://www.gnu.org/licenses/gpl.html), or “free software”). 
The code is open sourced with approval from the open sourcing committee and principal coordinators of the Blue Brain Project in March 2021. 

# Publications 

The volume reconstruction algorithms in _Ultraliser_ are based on the following paper. 

```
@article{abdellah2017reconstruction,
  title={Reconstruction and visualization of large-scale volumetric models of neocortical 
  circuits for physically-plausible in silico optical studies},
  author={Abdellah, Marwan and Hernando, Juan and Antille, Nicolas and Eilemann, Stefan and 
  Markram, Henry and Sch{\"u}rmann, Felix},
  journal={BMC bioinformatics},
  volume={18},
  number={10},
  pages={402},
  year={2017},
  publisher={BioMed Central}
}
```

# Acknowledgement & Funding
_Ultraliser_ is developed by the Visualization team at the [Blue Brain Project](https://bluebrain.epfl.ch/page-52063.html), [Ecole Polytechnique Federale de Lausanne (EPFL)](https://www.epfl.ch/). Financial support was provided by competitive research funding from [King Abdullah University of Science and Technology (KAUST)](https://www.kaust.edu.sa/en).



# Attributions 


# Contact

For more information on _Ultraliser_, comments or suggestions, please contact:

__Marwan Abdellah__  
Scientific Visualiation Engineer  
Blue Brain Project  
[marwan.abdellah@epfl.ch](marwan.abdellah@epfl.ch) 
 
__Felix Schürmann__  
Co-director of the Blue Brain Project    
[felix.schuermann@epfl.ch](samuel.lapere@epfl.ch) 

Should you have any questions concerning press enquiriries, please contact:

__Kate Mullins__  
Communications  
Blue Brain Project  
[kate.mullins@epfl.ch](kate.mullins@epfl.ch)