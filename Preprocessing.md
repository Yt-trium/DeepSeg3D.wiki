# Preprocessing

Now that we have a dataset in the right format (NIFTI), we still have some preprocessing steps to do before we can start.

## Preprocessing made once and for all
### Isotrope images

An isotrope image is an uniform image in all orientations. The original voxel spacing of the images is (0.513393 x 0.513393 x 0.800003) and we want to have something looking like (A x A x A). I choose to take the minimum value as A so my voxel spacing is (0.513393 x 0.513393 x 0.513393).

You can use the script isotrope located in the tools folder which is using DIPY.

> python3 tools/isotrope.py ../Datasets/Bullitt ../Datasets/Bullitt_isotrope

The value of each voxel is an uint16 with a value between 0 and 1323.  
log<sub>2</sub>(1323) = 10.36 so we need at least 11 bits per voxel.  
The original image size is 448 x 448 x 128.  
The isotrope image size is 448 x 448 x 199.  

## Preprocessing made at runtime

### Intensity normalization and projection