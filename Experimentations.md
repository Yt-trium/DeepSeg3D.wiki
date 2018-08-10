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
#### Patchs (64 x 64 x 64)

| Model | time for 100 epochs | best model train loss | best model valid loss | best model prediction dice |
|-------|---------------------|-----------------------|-----------------------|----------------------------|
|  DFT  |                     |                       |                       |                            |
|  DFZ  |                     |                       |                       |                            |
|  5KS  |                     |                       |                       |                            |
|  SPD  |                     |                       |                       |                            |

#### Full images (224 x 224 x 96)

| Model | time for 100 epochs | best model train loss | best model valid loss | best model prediction dice |
|-------|---------------------|-----------------------|-----------------------|----------------------------|
|  DFT  |                     |                       |                       |                            |
|  DFZ  |                     |                       |                       |                            |
|  5KS  |                     |                       |                       |                            |
|  SPD  |                     |                       |                       |                            |