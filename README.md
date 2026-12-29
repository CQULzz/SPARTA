# SPARTA: Learning Smooth State-Dependent Traversability from Dense Point CLouds

<span class="author-block">
    <a href="https://zhdphilip.github.io/">Zihao Dong</a><sup>1</sup>,
</span>
<span class="author-block">
    <a href="https://alanpapalia.github.io/">Alan Papalia</a><sup>12</sup>,
</span>
<span class="author-block">
    <a href="https://scholar.google.com/citations?user=Y2Ge54EAAAAJ&hl=en">Leonard Jung</a><sup>1</sup>,
</span>
<span class="author-block">
    <a href="https://scholar.google.com/citations?user=mg5AwucAAAAJ&hl=en&oi=ao">Alenna Spiro</a><sup>1</sup>,
</span>
<span class="author-block">
    <a href="https://scholar.google.com/citations?user=IcbuLWkAAAAJ&hl=en">Philip R. Osteen</a><sup>3</sup>,
</span>
<span class="author-block">
    <a href="https://openreview.net/profile?id=~Christa_S._Robison1">Christa S. Robison</a><sup>3</sup>,
</span>
<span class="author-block">
    <a href="https://neu-autonomy.github.io/lab_website/">Michael Everett</a><sup>1</sup>
</span>

<sup>1</sup>Northeastern Univeristy, <sup>2</sup>University of Michigan, Ann Arbor, <sup>3</sup> DEVCOM Army Research Laboratory (ARL)

Official Repository for CoRL 2025 paper: [Learning Smooth State-Dependent Traversability from Dense Point Clouds](https://arxiv.org/pdf/2506.04362).

## Updates
- Code: Our code for training pipeline, model checkpoints, and a simulated experiment with unicycle dynamics, has been released!

## About
In our paper **SPARTA**, we propose a novel method to predict traversability conditioned on vehicle approach angle, and a dense point cloud representation of the terrain. Instead of directly encoding the approach angle as model input, our model takes in the point cloud and predicts an analytical function (represented using Fourier basis functions) that maps angle of approach to the target risk variable distribution. The function, once computed for a terrain patch, can be queried efficiently with
minimal computation overhead for any angle of approach at any timestep when integrated with modern planners
like MPPI. This repositiory contains the official training pipeline, model checkpoints, and a simulated experiment using unicycle dynamics. 

https://github.com/user-attachments/assets/db80e006-8f6f-4e85-86b0-2b9b5f02a342

</br>
<p align='center'>
    <img src="./asset/pipeline.png" width="720">
</p>

## Installation
1. Clone this repository:
```bash
git clone git@github.com:neu-autonomy/SPARTA.git
```

2. Dependencies:
- Install dependencies using mamba (recommanded) or conda:
```bash
mamba env create -f sparta_environment.yml
```
- and install [pointpillars backbone](https://github.com/zhulf0804/PointPillars?tab=readme-ov-file#install):
```bash
python setup.py build_ext --inplace
pip install .
```
- **Important:** A common failure when installing the pointpillars backbone is a CUDA version mismatch. To 
solve the problem, make sure your installed pytorch version uses the **SAME** cuda version as in your system
level. For example, if your system level cuda is 11.8, make sure to install pytorch 2.x.x+cu118.

### Windows native CUDA build for RTX 5060 Ti

The following setup was validated on Windows with an RTX 5060 Ti:

| Component | Validated version |
| --- | --- |
| NVIDIA CUDA Toolkit | 12.8.1, `nvcc` 12.8.93 |
| Visual Studio Build Tools | 2022, MSVC 19.44.35230 |
| Python | 3.12.10 |
| PyTorch | 2.11.0+cu128 |
| GPU target | `sm_120` |

Install Visual Studio 2022 Build Tools with the **Desktop development with C++** workload, then install
[CUDA Toolkit 12.8](https://developer.nvidia.com/cuda-12-8-0-download-archive). The CUDA Toolkit and PyTorch
CUDA runtime versions should stay on the same 12.8 release line.

Create the Python environment and install the runtime dependencies:

```powershell
py -3.12 -m venv .venv-cu128
.\.venv-cu128\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128
python -m pip install pyyaml tensorboard tqdm open3d matplotlib sympy fsspec networkx ninja
```

Build the official CUDA voxelization extension from an **x64 Native Tools** environment. The batch commands
below set the compiler environment, target `sm_120`, and place temporary compiler files in a normal writable
directory:

```bat
@echo off
call "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\Common7\Tools\VsDevCmd.bat" -arch=x64
set CUDA_HOME=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.8
set CUDA_PATH=%CUDA_HOME%
set PATH=%CUDA_HOME%\bin;%CUDA_HOME%\libnvvp;%PATH%
set TORCH_CUDA_ARCH_LIST=12.0
set DISTUTILS_USE_SDK=1
set MAX_JOBS=2
set TEMP=%CD%\native_tmp
set TMP=%CD%\native_tmp
if not exist "%TEMP%" mkdir "%TEMP%"
python setup.py build_ext --inplace
```

Verify that the compiled extension is selected instead of the PyTorch fallback:

```powershell
python -c "import torch, model.ops.voxel_module as vm; print(torch.__version__, torch.version.cuda); print(torch.cuda.get_device_name(0)); print(vm.VOXELIZATION_BACKEND)"
```

The final line should print `cuda_extension`. A missing CUDA Toolkit or MSVC installation causes the build to
stop before the extension is created. The repository includes a PyTorch fallback for machines that only have a
CUDA-enabled PyTorch wheel, but the native build check requires `cuda_extension`.

Run the complete example with the native backend:

```powershell
$env:PYTHONPATH = (Get-Location)
$env:MPLBACKEND = "Agg"
python -m example.precompute_coefficients
python -m example.mppi_unicycle
```

## Dataset

Our dataset can be downloaded at: [google drive](https://drive.google.com/file/d/1VMmWyQ_ksL-tIpy2Lo-wDjLWZEKfvsBo/view?usp=sharing).
After downloading the dataset, unzip and place the folder under `SPARTA/beamng_dataset`.

Expected directory structure:
```
SPARTA \
- beamng_dataset\
- - tech_ground_deformation_distribution_raw\
- - - train\
- - - - ...
- - - test\
- - - - ...
```

## Training
Start training by running:
```bash
# For angle-conditioned model: 
python3 train_terrain_traversability_with_angle.py --config config/tire_deformation_fouer_new.yaml

# For angle-free model:
pythoh3 train_terrain_traversability_angle_free.py --config config/tire_deformation_angle_free.yaml
```
The config files for the hyperparameters can be found under the folder `SPARTA/config`. Note re-running training with
same config files will override checkpoints saved in `SPARTA/checkpoints/{experiment_name}`.

The training progress is logged via `tensorboard`, whose logdir is specified in the config files under train -> logdir. 
(Note: we improved the training pipeline for AngleInput and managed to achieve a ~0.015 lower test EMD2 loss as reported
in the initial manuscript)

</br>

<p align='center'>
    <img src="./asset/train_curve.png">
    <img src="./asset/eval_curve.png">
</p>


## Evaluation on Unicycle
We have re-created the environment for our hardware experiment using a simplified unicycle dynamics model.

- First [download](https://drive.google.com/drive/folders/1B_7xh2c8yy_2D0IHtr1CJp4Ii0SI42SQ?usp=sharing) 
the dense point cloud of the obstacles. The google drive folder also contains the coefficient/elevation maps
we generated with our trained checkpoints. The files should be placed under `SPARTA/example`.

- To run the example:
```bash
# Precompute the Fourier coefficients and elevation map
python3 -m example.precompute_coefficients

# Running simulated experiments using MPPI + Unicycle
python3 -m example.mppi_unicycle
```

- Expected output using our checkpoint (tire_deformation_fourier_new): While our model consistently identifies 
the safe path (left) in all 10 trials, the elevation baseline treats the passage ways as equally risky, 
and consistently choose the risky path then the goal is to its right.

</br>
<p align='center'>
    <img src="./asset/ours_(0,5.5).png" width=200>
    <img src="./asset/ours_(1,5.5).png" width=200>
    &nbsp;
    <img src="./asset/elev_(0,5.5).png" width=200>
    <img src="./asset/elev_(1,5.5).png" width=200>
</p>

## Citation
```bibtex
@article{dong2025learning,
  title={Learning Smooth State-Dependent Traversability from Dense Point Clouds},
  author={Dong, Zihao and Papalia, Alan and Jung, Leonard and Spiro, Alenna and Osteen, Philip R and Robison, Christa S and Everett, Michael},
  journal={arXiv preprint arXiv:2506.04362},
  year={2025}
}
```

## Acknowledgement
Our backbone is built from the [pointpillars](https://github.com/zhulf0804/PointPillars). 
