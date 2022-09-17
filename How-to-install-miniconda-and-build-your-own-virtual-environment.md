# What is miniconda?
 - `Miniconda` is a free minimal installer for conda. It is a small, bootstrap version of Anaconda that includes only conda, Python, the packages they depend on, and a small number of other useful packages, including pip, zlib and a few others.
 - Use `miniconda` to create a virtual environment with specific Python version. Prefix `mini-` stand for simplified version of conda.
 - Install necessary packages (for WPC Python driver) via `pip` in miniconda.
 - Follow six-step guide below to install `miniconda` and build virtual environment. 

# 1. Install miniconda
 - Link: https://docs.conda.io/en/latest/miniconda.html
 - Choose `Miniconda3 Windows 64-bit` with `Windows` platform.
<img src='https://user-images.githubusercontent.com/45706135/177120549-55436fbf-3e1e-4cfe-9c46-8376a253af47.png' width="600px"/>

 - Choose Just Me (recommended)
<img src='https://user-images.githubusercontent.com/45706135/188844421-62385fdb-7765-4f5d-a33e-8f949330734c.jpg' width="600px"/>
 
 - **Do not** click Add Miniconda3 to my PATH environment variable
<img src='https://user-images.githubusercontent.com/45706135/188845151-ebbe5409-bf52-49a5-95c1-94420bc03fe8.jpg' width="600px"/>

# 2. Open miniconda
- Open `Anaconda Prompt (miniconda3)` and run it as administrator.
<img src='https://user-images.githubusercontent.com/45706135/177121424-f2b7f50b-d171-41ab-9d16-1807be6e9277.png' width="600px"/>

# 3. Creating virtual environment in miniconda 

```
$ conda create --name <myenv> python=<a.b>  
```
   - `<myenv>`is environment name you want to create, `<a.b>`is preferred python version.
   - For example: If I want to create myenv310 environment with python version 3.10.

> conda create --name myenv310 python=3.10

<img src='https://user-images.githubusercontent.com/45706135/177123923-30cfeb78-5dd4-4b5d-835a-21f4fdaefb98.png' width="600px"/>
 
- Press `y` in console and starting environment installation.

<img src='https://user-images.githubusercontent.com/45706135/177123986-16438432-647e-4ac3-b55e-711555eaa661.png' width="600px"/>

- If you see these messages on the screen, it means installation successfully.

<img src='https://user-images.githubusercontent.com/45706135/177124266-1e126b57-7161-42c1-9415-cf2c47e032ca.png' width="600px"/>

# 4. Enter virtual environment `myenv310` in miniconda.
- Warning: By default, your environment is in `base`, you have to switch your environment to `myenv310` manually.
- Activate environment `myenv310`.

```
$ conda activate <myenv>
```
> conda activate myenv310

<img src='https://user-images.githubusercontent.com/45706135/177126050-0aa9660c-eaa3-4860-af2b-b094f29dcf27.png' width="600px"/>

# 5. Installation

Install `wpcsys` using `pip`:

```
$ pip install wpcsys
```

<img src='https://user-images.githubusercontent.com/45706135/189511473-427face6-eb71-4653-98ce-9eb82123cc42.JPG' width="600px"/> 

# 6. Check installed packages
```
 $ pip list -v 
```

<img src='https://user-images.githubusercontent.com/45706135/189511569-7fcf399b-3a10-4ed9-bb4b-896db51a6f65.JPG' width="600px"/> 

# General Conda Commands
* `conda create --name <your_env_name> python=<Python_version>` : Create new environment, specify version of python, and install packages.
* `conda activate <your_env_name>` : Activate an environment.
* `conda deactivate <your_env_name>` : Deactivate an environment. 
* `conda env remove -n <your_env_name>` : Delete conda environment.
* `conda info --envs` : List all environments.
* `conda list` : List all packages installed.

#### Using conda:

* `conda install <package_name>` : Install package in conda.
* `conda uninstall <package_name>` : Uninstall package in conda.

#### Using pip:

* `pip install <package_name>` : Install package in pip.
* `pip uninstall <package_name>` : Uninstall package in pip.