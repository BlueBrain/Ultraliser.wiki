# General Questions 

## Does Ultraliser create volumetric meshes? 

No. The current version of Ultraliser creates two-manifold watertight triangular surface meshes that can be used to create tetrahedral and hexahedral meshes using third-party applications like TetGen<sup>1</sup>, QuarTet<sup>2</sup>, GMsh<sup>3</sup>, and CGAL<sup>4</sup>. 

## Does Ultraliser read volumetric meshes? 

Yes. Ultraliser can read tetrahedral meshes created with TetGen and QuarTet to generate corresponding surface mesh models and volumes.

# References

1. Hang, Si. __"TetGen, a Delaunay-based quality tetrahedral mesh generator."__ ACM Trans. Math. Softw 41.2 (2015): 11.

2. Labelle, François, and Jonathan Richard Shewchuk. __"Isosurface stuffing: fast tetrahedral meshes with good dihedral angles."__ ACM SIGGRAPH 2007 papers. 2007. 57-es.

3. Geuzaine, Christophe, and Jean‐François Remacle. __"Gmsh: A 3‐D finite element mesh generator with built‐in pre‐and post‐processing facilities."__ International journal for numerical methods in engineering 79.11 (2009): 1309-1331.

4. Fabri, Andreas, and Sylvain Pion. __"CGAL: The computational geometry algorithms library.__" Proceedings of the 17th ACM SIGSPATIAL international conference on advances in geographic information systems. 2009.




