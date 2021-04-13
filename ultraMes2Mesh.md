ultraMes2Mesh

## About ultraMesh2Mesh 

         This tool reconstructs a watertight polygonal mesh from an input
         non-watertight mesh. The generated mesh can be also optimized to reduce the number of
         triangles while preserving the volume. The output mesh is guaranteed in all
         cases to be two-advanced with no self-intersecting faces unless the
         --ignore-self-intersections flag is enabled. 

## Arguments 

         --mesh: 
                 The full path to the input mesh that will be remeshed using
                 voxelization.

         --output-directory: 
                 Output directory where the results will be generated.

         --prefix: 
                 A prefix that will be used to label the output files. If this is not given
                 by the user, the name of the morphology file will be used.

         --bounds-file: 
                 A file that defines the bounding box that will be voxelized and
                 meshed.This option is used to select a region of interest from the space to
                 voxelize.

         --resolution: 
                 The base resolution of the volume, default 512.This resolution is set
                 to the larget dimension of the bounding box of the input dataset, and the
                 resolution of the other dimensions are computed accordingly.

         --auto-resolution: 
                 Sets the resolution of the volume based on the mesh dimensions.

         --voxels-per-micron: 
                 Number of voxels per micron in case --auto-resolution is used,
                 default 5.

         --edge-gap: 
                 Some little extra space to avoid edges intersection, default 0.0.

         --project-xy: 
                 Project the volume along the Z-axis.

         --project-xz: 
                 Project the volume along the Y-axis.

         --project-zy: 
                 Project the volume along the X-axis.

         --project-color-coded: 
                 Generate color-coded projections of the volume to help debugging it.

         --stack-xy: 
                 Create an image stack along the Z-axis of the volume.

         --stack-xz: 
                 Create an image stack along the Y-axis of the volume.

         --stack-zy: 
                 Create an image stack along the X-axis of the volume.

         --write-bit-volume: 
                 Create a bit volume, where each voxel is stored in a single bit.

         --write-nrrd-volume: 
                 Create an NRRD volume that is compatible with VTK.

         --write-byte-volume: 
                 Create a byte volume, where each voxel is stored in a single byte.

         --volume-type: 
                 Specify a volume format to perform the voxelization: [bit, byte,
                 voxel]. By default, it is a bit volume to reduce the memory foot print.

         --solid: 
                 Use solid voxelization to fill the interior of the surface volume.

         --vozelization-axis: 
                 The axis where solid voxelization operation will be performed. Use
                 one of the following options [x, y, z, or xyz]. If you use x or y or z the
                 voxelization will happen on a single axis, otherwise, using xyz will perform the
                 solid voxelization along the three main axes of the volume to avoid filling
                 any loops in the morphology.By default, the Z-axis solid voxelization
                 with xyz is applied if the --solid flag is set.

         --optimize-mesh: 
                 Optimize the reconstructed mesh.

         --optimization-iterations: 
                 Number of iterations to optimize the resulting mesh, default value 1.
                 If this value is set to 0, the optimization process will be ignored.

         --smooth-iterations: 
                 Number of iterations to smooth the reconstructed mesh, default 5.

         --flat-factor: 
                 A factor that is used for the coarseFlat function, default value is
                 0.05.

         --dense-factor: 
                 A factor that is used for the coarseDense function, default value is
                 4.0.

         --laplacian-filter: 
                 Use Laplacian filteration to remove the gird artifacts.

         --laplacian-iterations: 
                 Number of iterations to smooth the reconstructed mesh with Laplacian
                 filter, default 3.

         --ignore-self-intersections: 
                 Ignore, and take no action if the mesh has self intersecting faces.
                 This process will speed up the generation of the final mesh, but the output
                 mesh has no guarntees to be perfectly watertight.

         --ignore-dmc-mesh: 
                 Ignore the resulting mesh from the DMC operation.

         --export-obj: 
                 Export the output mesh to an .OBJ file.

         --export-ply: 
                 Export the output mesh to an .PLY file.

         --export-off: 
                 Export the output mesh to an .OFF file.

         --export-stl: 
                 Export the output mesh to an .STL file.

         --stats: 
                 Write the statistics.