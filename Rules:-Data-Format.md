![](https://www.protlr.com/system/comfy/cms/files/files/000/000/006/original/Blueprint_2x.png)

> Currently supported file types are **.mat** and **.nii** files. Your files should respect the following:

* For .mat files, the name of the file can be anything, but the array it contains should be named appropriately: MTdata (for the actual MT data array) or R1map / B1map / B0map / Mask respectively for a R1 / B1 / B0 or Mask file. Names are case-sensitive.

* For single slice (2D) imaging, MTdata is a 3D array with size [nx, ny, ndata], where nx/ny is the number of voxels in the x/y direction, and ndata is the number of data points for each voxel. For volume imaging (3D), MTdata is a 4D array with size [nx, ny, nz, ndata], where nx/ny/ndata are a above, and nz is the number of voxels in the z direction.

* Other files (R1map / B1map / B0map / Mask) are formatted as same as the MTdata, but without the last dimension (ndata).

* In the case of MT-SPGR, MTdata should be normalized, i.e. MTdata is m = M/M0, where M is the measured signal when an MT pulse is applied, and M0 is the measured signal using the same acquisition sequence, but without the MT pulse.

* R1map is an (optional) map with actual observed R1 values (in s-1).

* B1map is an (optional) map scaled such that pulse flip angle (α, in degrees) correction at each voxel is given by:
α’ = α × B1map.

* B0map is an (optional) map scaled such that pulse offset (Δ, in Hz) correction at each voxel is given by:
Δ’ = Δ + B0map.

* Mask is an (optional) logical map with 0 for masked voxels and 1 for voxels to be fitted.
