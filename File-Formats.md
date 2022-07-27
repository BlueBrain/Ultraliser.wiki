

# Input File Formats 

_Ultraliser_ has native support to read and write different types of data (meshes, volumes, images, image stacks and morphological skeletons) in several file formats. In this page, the user can find a comprehensive summary of all the file formats that can be read or written by _Ultraliser_.  

## Input Meshes 

The current version of _Ultraliser_ is capable of reading __polygonal__ surface meshes with the following file formats: 

+ [Wavefront object .OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file) files.
+ [Polygonal file format .PLY](https://en.wikipedia.org/wiki/PLY_(file_format)) files in ASCII encoding.
+ [Stereolithography file format .STL](https://en.wikipedia.org/wiki/STL_(file_format)) files.
+ [Object file format .OFF](https://en.wikipedia.org/wiki/OFF_(file_format)) files.
+ .H5 files: a custom format that was created by the [MICrONS consortium](https://www.microns-explorer.org/) to store the segmented meshes from their cortical dense reconstructions. The vertices and triangles are created into two different HDF5 groups. We implemented a specific reader to load those H5 meshes to directly convert all the reconstructions produced by the MICrONS consortium. 

> NOTE: If the input mesh has N-gons, where N > 8, the current version of _Ultraliser_ will NOT be capable of reading it. Therefore, it is recommended to triangulate this mesh in [MeshLab](https://www.meshlab.net/) or [Blender](https://www.blender.org/) and then load it in _Ultraliser_.  

> NOTE: All the generated surface meshes with _Ultraliser_ are triangular, i.e. composed of triangular patches only.

## Input Volumes

The current version of _Ultraliser_ is capable of reading volumes with the following file formats:

+ Nearly raw raster data files in [.NRRD](http://teem.sourceforge.net/nrrd/format.html) format.  
+ Ultraliser-based volume files in [.UVOL](Ultraliser-Volumes) format.
+ Raw volumes with seperate header file in .HDR/.IMG format. The .HDR file contains the type and dimensions of the data in ASCII encoding, while the .IMG file contains a raw sequence of binary values representing the volume data. 

## Input Morphologies 

The current version of _Ultraliser_ is capable of reading morphological skeletons of neurons, astrocytes and vasculature networks in several standard and customized file formats.

### Neuron Morphologies 
_Ultraliser_ can read neuron morphologies in the following file formats: 

+ The standard [.SWC](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html) format adopted by [NeuroMorpho.Org](https://neuromorpho.org/).  
+ The BBP- and HBP-specific file format .H5. This format is read by other applications like [NeuroMorphoVis](https://github.com/BlueBrain/NeuroMorphoVis), [NeuroM](https://github.com/BlueBrain/NeuroM) and [MorphIO](https://github.com/BlueBrain/MorphIO). 

Sample datasets can be found at the following data repositories: 
+ [NeuroMorpho.Org](https://neuromorpho.org/)
+ [NeuronDB](https://senselab.med.yale.edu/neurondb)
+ [NeuroMorphoVis](https://github.com/BlueBrain/NeuroMorphoVis/tree/master/data/morphologies)

### Astrocyte Morphologies 

Compared to neurons, available reconstructions of astroglial cells are sparse. Even complete astrocytic reconstructions (that have endfeet data) are extremely limited.
In fact, [NeuroMorpho.Org](https://neuromorpho.org) has ~6,000 astrocytes, but none of them contains any endfeet descriptions; only the arborizations of  perisynaptic and perivascular processes. These astrocyte morphologies are basically similar to neuron in their structure; they are also stored in the standard [.SWC](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html) format that describe arborizations and branching data. 

A recent research was published by Zisis et al, where the authors were capable of synthesizing biologically realistic astrocytic morphologies with endfeet data. The synthesis code is still closed source, but we also integrated a script that can create custom .H5 files that contain data of the arborization and endfeet, all integrated in a single file.  

In summary, _Ultraliser_ can read astroglial morphologies with the following file formats: 

+ [.SWC](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html)
+ .H5 
### Vasculature Morphologies

Currently, and to the best of out knowledge, there is no standard file format for describing the connectivity of vascular networks that are represented by cyclic graphs. Nevertheless, there are a few file formats that are becoming quite common and have been already used by several applications for vasculature visualization, analysis and meshing.  

The standard [.SWC](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html) file format that is mainly used to store branching details of neuronal and astroglial morphologies is used in several contexts to store the connectivity of vascular networks. A workaround is made to represent the loops (cycles). 
There are several SWC morphology samples available from the [Brain Vasculature (BraVa) database](http://cng.gmu.edu/brava). 
The Brain Vasculature (BraVa) database contains digital reconstructions of the human brain arterial 
arborizations from 61 healthy adult subjects along with extracted morphological measurements.
The arterial arborizations include the six major trees stemming from the circle of Willis, 
namely: the left and right Anterior Cerebral Arteries (ACAs), Middle Cerebral Arteries (MCAs), 
and Posterior Cerebral Arteries (PCAs). 

A recent tool called VessMorphoVis was designed to visualize, analyse and mesh vascular morphologies. This tool introduced a new file format called [.VMV](https://github.com/BlueBrain/VessMorphoVis/wiki/File-Formats). _Ultraliser_ has full native support to load VMV files. 

_Ultraliser_ also supports loading H5 morphology files that are designed for internal usage by the Blue Brain Project. 

In summary, _Ultraliser_ can read morphologies of vascular networks with the following file formats: 

+ [.SWC](http://www.neuronland.org/NLMorphologyConverter/MorphologyFormats/SWC/Spec.html)
+ [.VMV](https://github.com/BlueBrain/VessMorphoVis/wiki/File-Formats)
+ .H5

# Output File Formats 
Similarily, _Ultraliser_ generates different types of data (meshes, volumes, projections, statistical analysis data) in several file formats.  

## Output Meshes

The current version of _Ultraliser_ is capable of writing __triangular__ surface meshes with the following file formats: 

+ [Wavefront object .OBJ](https://en.wikipedia.org/wiki/Wavefront_.obj_file) files.
+ [Polygonal file format .PLY](https://en.wikipedia.org/wiki/PLY_(file_format)) files in ASCII encoding.
+ [Stereolithography file format .STL](https://en.wikipedia.org/wiki/STL_(file_format)) files.
+ [Object file format .OFF](https://en.wikipedia.org/wiki/OFF_(file_format)) files.


It can export meshes to the following items 
+ structure 
+ Bounding Volumes 
+ Volume Grids 

## Output Volumes 

The current version of _Ultraliser_ is capable of writing volumes with the following file formats:

+ Nearly raw raster data files in [.NRRD](http://teem.sourceforge.net/nrrd/format.html) format.  
+ Ultraliser-based volume files in [.UVOL](Ultraliser-Volumes) format.
+ Raw volumes with seperate header file in .HDR/.IMG format. The .HDR file contains the type and dimensions of the data in ASCII encoding, while the .IMG file contains a raw sequence of binary values representing the volume data. 

## Output Images  

The current version of _Ultraliser_ is capable of writing images (mainly projection images) in the following file format(s):

+ Portable Pixmap Format [.PPM](https://en.wikipedia.org/wiki/Netpbm#File_formats). 






