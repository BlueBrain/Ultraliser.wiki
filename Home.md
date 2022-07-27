# Introduction 

_Ultraliser_ is an __unconditionally robust__ and __optimized__ framework dedicated primarily to **_in silico_ neuroscience** research. _Ultraliser_ is capable of generating high fidelity and multiscale 3D neuroscientific models - such as: nuclei, mitochondria, endoplasmic reticula, neurons, astrocytes, pericytes, neuronal branches with dendritic spines, minicolumns with thousands of neurons and large networks of cerebral vasculature - with realistic geometries. 

_Ultraliser_ implements an effective voxelization-based remeshing engine that can rasterize non-watertight surface meshes - in the form of triangular soups - into high resolution volumes, with which we can reconstruct topologically accurate, adaptively optimized and watertight surface manifolds. 

In addition to their importance for accurate quantitative analysis, resulting models are primarily intended to automate the process of conducting supercomputer simulations of neuroscience experiments; complementing _in vivo_ and _in vitro_ techniques. 

Watertight triangular meshes are used for (i) performing 3D particle simulations, (ii) mesh-based skeletonization, in which accurate morphologies of cellular structures are obtained for performing 1D compartmental simulations and (iii) tetrahedralization, in which we can generate tetrahedral volume meshes for 3D reaction-diffusion simulations.
Annotated volumetric tissue models are also used in _in silico_ imaging studies, where we can simulate optical imaging experiments with brightfield or fluorescence microscopy<sup>10</sup>. 
A high-level overview of _Ultraliser's_ workflow is graphically illustrated in __Figure 1__.

<figure>
<p align="center">
  <img width="1000" src="images/workflows/workflow.jpeg">
</p>
<figcaption>
<p align="justify">
<strong>Figure 1</strong> A high-level overview of Ultraliser's workflow showing its subsequent stages (surface and solid voxelization, mesh reconstruction and optimization) including the different data formats that can be processed within its workflow (masks, gray-scale volumes, polygonal surface meshes, morphological skeletons and tetrahedral volumetric meshes).
Ultraliser creates high-fidelity, adaptively optimized and watertight surface manifolds and large-scale annotated volumes. The surface meshes are used directly for molecular simulations, and can be further processed to create volumetric (tetrahedral or hexahedral) meshes for performing reaction-diffusion simulation. They can be also used by mesh-based skeletonization applications to skeletonize accurate morphological counterparts. The annotated volumes are used in <em>in silico</em> optical imaging experiments<sup>10</sup>.
</p>
</figcaption>
</figure>

## Features 

+ Reconstruction of high fidelity, optimized<sup>1</sup> and two-manifold watertight<sup>2</sup> triangular mesh models from non-watertight inputs represented by polygonal soups. 
+ Surface mesh smoothing and optimization using [Laplacian operators](https://en.wikipedia.org/wiki/Laplacian_smoothing) and feature-preserving adaptive mesh optimization<sup>1</sup>.
+ Reconstruction of large-scale volumetric models<sup>3</sup> from non-watertight input meshes using high performance [surface and solid voxelization](Mesh-Voxelization). 
+ Reconstruction of optimized and smooth surface meshes from input volumes using parallel implementations of the standard marching cubes<sup>4</sup> algorithm and the advanced dual marching cubes<sup>5</sup> algorithm. 
+ Reconstruction of optimized and smooth surface meshes from input binary masks of segmened data. 
+ Reconstruction of geometrically realistic watertight mesh models of spiny neurons from corresponding morphological skeletons<sup>6</sup> .
+ Reconstruction of geometrically realistic watertight mesh models of complete astroglial cells<sup>8</sup>  (with endfeet) from input morphological skeletons and endfeet surface patches<sup>9</sup> .        
+ Reconstruction of high-fidelity, optimized and multi-partitioned vascular meshes from fragmented and large-scale vascular network graphs<sup>7</sup>. 
+ Morphology, mesh and volume quantiative and qualitative analysis. 
+ Generation of color-coded multi-axis projections of spatial data (morphologies, meshes and volumes) for visual analytics. 

# Installation 

_Ultraliser_ uses the CMake build system to compile. Detailed installation instructions are available in this [page](Installation).



# Applications 

## Primary Applications 

_Ultraliser_ comes integrated with the following primary applications:

1. __ultraMesh2Mesh__, which reconstructs a two-manifold  watertight mesh from a non-watertight input mesh. ([Documentation](App-ultraMesh2Mesh), [Examples](Examples-ultraMesh2Mesh))

2. __ultraMeshes2Mesh__, which reconstructs a two-manifold watertight mesh from a list of non-watertight input meshes ([Documentation](App-ultraMeshes2Mesh), [Examples](Examples-ultraMeshes2Mesh))

3. __ultraMesh2Volume__, which reconstructs a large-scale tagged volume from a non -watertight input mesh. ([Documentation](App-ultraMesh2Volume), [Examples](Examples-ultraMesh2Volume))

4. __ultraVolume2Mesh__, which reconstructs a two-manifold watertight mesh from an input volume, based on a given isovalue. ([Documentation](App-ultraVolume2Mesh), [Examples](Examples-ultraVolume2Mesh))

5. __ultraMask2Mesh__, which reconstructs a two-manifold watertight mesh from a **segmented** binary mask in .TIFF format. ([Documentation](App-ultraMask2Mesh), [Examples](Examples-ultraMask2Mesh))

6. __ultraNeuroMorpho2Mesh__, which reconstructs a two-manifold watertight neuronal surface mesh from its morphological description. ([Documentation](App-ultraNeuroMorpho2Mesh), [Examples](Examples-ultraNeuroMorpho2Mesh))   

7. __ultraAstroMorpho2Mesh__, which reconstructs a two-manifold watertight astroglial surface mesh from its morphological description including endfeet data. ([Documentation](App-ultraAstroMorpho2Mesh), [Examples](Examples-ultraAstroMorpho2Mesh))   

8. __ultraVessMorpho2Mesh__, which reconstructs a two-manifold watertight vascular surface mesh from an input graph that represents the vascular network. ([Documentation](App-ultraAstroMorpho2Mesh), [Examples](Examples-ultraAstroMorpho2Mesh)) 

## Auxiliary Applications

_Ultraliser_ integrates a list of other secondary applications including:

1. __ultraH5MeshConverter__, which converts an input mesh stored in H5 format (the format is available from the [MICrONS Explorer](https://www.microns-explorer.org/)) into .OBJ, .PLY, .OFF or .STL standard format. ([Documentation](ultraH5MeshConverter))  

2. __ultraMeshQualityChecker__

3. __ultraCleanMesh__

4. __ultraSampleVascularMorphology__ 

5. __ultraScaleMesh__, which scales an input mesh along the XYZ dimensions -efficiently- based on a user-defined scale factor. This application is required when the measurements of the model are made at nm scale, not at um scale.  

6. __ultraSplitPartitions__, which splits an input mesh with multiple partitions into multiple output meshes, each has a single partition (or island). This application checks also if the input mesh is watertight or not. ([Documentation](ultraSplitPartitions))   

7. __ultraVerifyVMVConnectivity__, which efficiently verifies the connectivity of an input VMV vascular network to ensure that the entire graph is connected. If the input graph does not have the section-to-section connectivity information, this application creates a new graph that includes the section-to-section connectivity data. ([Documentation](ultraVerifyVMVConnectivity))  


# Known Bugs or Feature Requests

Please refer to the [github issue tracker](https://github.com/BlueBrain/Ultraliser/issues?utf8=%E2%9C%93&q=) for fixed and open bugs. User can also report any bugs and request new features needed for their research. We are happy to provide direct [support](#contact) . 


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

* The volume reconstruction code is an extension to the work of [Marwan Abdellah's](http://marwan-abdellah.com/) [PhD (In silico Brain Imaging: Physically-plausible Methods for Visualizing Neocortical Microcircuitry)](https://infoscience.epfl.ch/record/232444?ln=en). 

* The mesh optimization code in _Ultraliser_ is based on the routiens provided by the [GAMer (Geometry-preserving Adaptive MeshER) library](http://fetk.org/codes/gamer/). GAMer is developed by _Z. Yu, M. Holst, Y. Cheng, and J.A. McCammon_, and can be redistributed and modified under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or any later version.

* The watertighness verification code in _Ultraliser_ is based on an extended version of the [MeshFix library](https://github.com/MarcoAttene/MeshFix-V2.1). MeshFix is developed by _Marco Attene_, Consiglio Nazionale delle Ricerche, Istituto di Matematica Applicata e Tecnologie Informatiche, Sezione di Genova, IMATI-GE / CNR, and can be redistributed and modified under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or any later version.    

* The mesh analysis code is implemented based on the metrics described in the [The Verdict Geometric Quality Library](https://coreform.com/papers/verdict_quality_library.pdf). 

* The morphology analysis code is implemented based on the metrics described in [NeuroMorphoVis](https://github.com/BlueBrain/NeuroMorphoVis/wiki/Analysis). 

* The values of the colormaps used to generate the color-coded projections are obtained from the [matplotlib](https://matplotlib.org/) library.

* The H5 morphology samples are available with permissions from the [Blue Brain Project, Ecole Polytechnique Federale de Lausanne (EPFL)](https://www.epfl.ch/research/domains/bluebrain/).

* The SWC morphology samples of neurons and astrocytes are available from NeuroMorpho.Org. [NeuroMorpho.Org](neuromorpho.org) is a centrally curated inventory or repository of digitally reconstructed neurons associated with peer-reviewed publications.

* The SWC morphology samples of brain vasculature are available from the [Brain Vasculature (BraVa) database](http://cng.gmu.edu/brava). 
The Brain Vasculature (BraVa) database contains digital reconstructions of the human brain arterial 
arborizations from 61 healthy adult subjects along with extracted morphological measurements.
The arterial arborizations include the six major trees stemming from the circle of Willis, 
namely: the left and right Anterior Cerebral Arteries (ACAs), Middle Cerebral Arteries (MCAs), 
and Posterior Cerebral Arteries (PCAs). 
Citation: [Susan N. Wright, Peter Kochunov, Fernando Mut Maurizio Bergamino, Kerry M. Brown, John C. Mazziotta, 
Arthur W. Toga, Juan R. Cebral, Giorgio A. Ascoli. 
Digital reconstruction and morphometric analysis of human brain arterial vasculature from magnetic 
resonance angiography. NeuroImage, 82, 170-181, (2013)](http://dx.doi.org/10.1016/j.neuroimage.2013.05.089). 

* The VMV vascular morphologies are available with permissions from [Pablo Blinder, Department of Neurobiology, Faculty of Life Sciences at Tel Aviv University](https://english.tau.ac.il/profile/pb). 

* The H5 vascular morphologies are available with permissions from the 
[Blue Brain Project](https://bluebrain.epfl.ch/page-52063.html), 
[Ecole Polytechnique Federale de Lausanne (EPFL)](https://www.epfl.ch/). The original dataset 
courtesy of [Bruno Weber](https://www.neuroscience.uzh.ch/en/about/people/steering/Weber.html), 
University of Zurich, Switzerland.

* The table of contents for all the user documentation pages are generated with [markdown-toc](http://ecotrust-canada.github.io/markdown-toc/).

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

# References

1. YU, Zeyun, HOLST, Michael J., CHENG, Yuhui, et al. __Feature-preserving adaptive mesh generation for molecular shape modeling and simulation__. Journal of Molecular Graphics and Modelling, 2008, vol. 26, no 8, p. 1370-1380.

2. ATTENE, Marco. __A lightweight approach to repairing digitized polygon meshes__. The visual computer, 2010, vol. 26, no 11, p. 1393-1406.

3. ABDELLAH, Marwan, HERNANDO, Juan, ANTILLE, Nicolas, et al. __Reconstruction and visualization of large-scale volumetric models of neocortical circuits for physically-plausible in silico optical studies__. BMC bioinformatics, 2017, vol. 18, no 10, p. 39-50.

4. LORENSEN, William E. et CLINE, Harvey E. __Marching cubes: A high resolution 3D surface construction algorithm. ACM siggraph computer graphics__, 1987, vol. 21, no 4, p. 163-169.

5. NIELSON, Gregory M. __Dual marching cubes__. In : IEEE visualization 2004. IEEE, 2004. p. 489-496. 

6. ABDELLAH, Marwan, HERNANDO, Juan, EILEMANN, Stefan, et al. __NeuroMorphoVis: a collaborative framework for analysis and visualization of neuronal morphology skeletons reconstructed from microscopy stacks__. Bioinformatics, 2018, vol. 34, no 13, p. i574-i582.

7. ABDELLAH, Marwan, GUERRERO, Nadir Román, LAPERE, Samuel, et al. __Interactive visualization and analysis of morphological skeletons of brain vasculature networks with VessMorphoVis__. Bioinformatics, 2020, vol. 36, no Supplement_1, p. i534-i541. 

8. ZISIS, Eleftherios, KELLER, Daniel, KANARI, Lida, et al. __Digital reconstruction of the neuro-glia-vascular architecture__. Cerebral Cortex, 2021, vol. 31, no 12, p. 5686-5703. 

9. ABDELLAH, Marwan, FONI, Alessandro, ZISIS, Eleftherios, et al. __Metaball skinning of synthetic astroglial morphologies into realistic mesh models for in silico simulations and visual analytics__. Bioinformatics, 2021, vol. 37, no Supplement_1, p. i426-i433.

10. ABDELLAH, Marwan. __In silico brain imaging: physically-plausible methods for visualizing neocortical microcircuitry__. EPFL, 2017.

--- 

<p align="center">
	Copyright © 2022 - Blue Brain Project / Ecole Polytechnique Fédérale de Lausanne (EPFL)</br>
</p>
<p align="center">
	<img src="https://github.com/BlueBrain/NeuroMorphoVis/wiki/images/logos/epfl-logo.png" width=200>
</p>
