# Experimentations

This experimentation use the Bullitt_Isotrope_light_mult32 dataset.

## Unet model parameters and hyperparameter experimentation

This experimentation aims to highlighting the advantages and disadvantages of the different parameters and hyperparameters on a 3D unet model.

### Model specifications
* DFT (Default : unet_exp_1 with default parameters)
* DFZ (Double Filter Size : filters_mult = 2)
* 5KS (5 Kernel Size : change kernel size to (5 x 5 x 5))
* SPD (SPatial Dropout : use SpatialDropout3D instead of Dropout)

### Results
#### Patchs (64 x 64 x 64) (unet_exp_1)

patch_size_x = 64  
patch_size_y = 64  
patch_size_z = 64  
batch_size = 2  
steps_per_epoch = 500  
epochs = 100  

| Model | time for 100 epochs | best model train loss | best model valid loss | best model prediction dice coef |
|-------|---------------------|-----------------------|-----------------------|---------------------------------|
|  DFT  | 10132 s             | -0.64114              | -0.65603              | 0.63938                         |
|  DFZ  | 19329 s             | -0.66005              | -0.66816              | 0.65519                         |
|  5KS  | 25211 s             | -0.64559              | -0.65732              | 0.63030                         |
|  SPD  |  9868 s             | -0.63552              | -0.65994              | 0.62955                         |

#### Full images (224 x 224 x 96) (unet_exp_2)

patch_size_x = 224  
patch_size_y = 224  
patch_size_z = 96  
batch_size = 1  
epochs = 1000  

| Model | time for 1000 epochs | best model train loss | best model valid loss | best model prediction loss coef |
|-------|----------------------|-----------------------|-----------------------|---------------------------------|
|  DFT  |                      |                       |                       |                                 |
|  DFZ  |                      |                       |                       |                                 |
|  5KS  |                      |                       |                       |                                 |
|  SPD  |                      |                       |                       |                                 |