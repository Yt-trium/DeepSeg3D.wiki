# Usage

Basic usage :  
* Training : `python3 DeepSeg3D.py config.txt`
* Prediction : `python3 DeepSeg3D.py config.txt model-XXX.h5`

GPU usage and `CUDA_VISIBLE_DEVICES` environment variable :  
* GPU information : `nvidia-smi`
* Limit GPU usage : `CUDA_VISIBLE_DEVICES=0,1,2,...`
* Use CPU only : `CUDA_VISIBLE_DEVICES=''`
* `CUDA_VISIBLE_DEVICES` environment variable can be edited with `os.environ['CUDA_VISIBLE_DEVICES'] = '2'`

Nohup :  
* Nohup is a Unix command that allows you to start a process that will remain active even after the initiating user logs out. Combined with the ampersand `&` that allows background running, nohup allows you to create processes that run transparently without being dependent on the user.

Examples :  
* `CUDA_VISIBLE_DEVICES=0,1 nohup python3 DeepSeg3D.py ./config.txt &`
* `CUDA_VISIBLE_DEVICES=2,3 nohup python3 DeepSeg3D.py ./config.txt model-XXX.h5 &`

Remove 90% of saved models in logs folders
* `rm ./logs*/model-[0-9][0-9][1-9]*`