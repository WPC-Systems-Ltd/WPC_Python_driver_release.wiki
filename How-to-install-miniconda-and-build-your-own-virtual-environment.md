# What is miniconda?
 - `Miniconda` is a free minimal installer for conda. It is a small, bootstrap version of Anaconda that includes only conda, Python, the packages they depend on, and a small number of other useful packages, including pip, zlib and a few others.
 - Use `miniconda` to create a virtual environment with specific Python version. Prefix `mini-` stand for simplified version of conda.
 - Install necessary packages (for WPC Python driver) via `pip` in miniconda.
 - Follow six-step guide below to install `miniconda` and build virtual environment. 

# 1. Install miniconda
 - Link: https://docs.conda.io/en/latest/miniconda.html
 - Choose `Miniconda3 Windows 64-bit` with `Windows` platform.
![圖片](https://user-images.githubusercontent.com/45706135/177120549-55436fbf-3e1e-4cfe-9c46-8376a253af47.png)

# 2. Open miniconda
- Open `Anaconda Prompt (miniconda3)` and run it as administrator.

![圖片](https://user-images.githubusercontent.com/45706135/177121424-f2b7f50b-d171-41ab-9d16-1807be6e9277.png)

# 3. Creating virtual environment in miniconda 

```
$ conda create --name <myenv> python=<a.b>  
```
   - `<myenv>`is environment name you want to create, `<a.b>`is preferred python version.
   - For example: If I want to create myenv310 environment with python version 3.10.

> conda create --name myenv310 python=3.10

![圖片](https://user-images.githubusercontent.com/45706135/177123923-30cfeb78-5dd4-4b5d-835a-21f4fdaefb98.png)

- Press `y` in console and starting environment installation.

![圖片](https://user-images.githubusercontent.com/45706135/177123986-16438432-647e-4ac3-b55e-711555eaa661.png)

- If you see these messages on the screen, it means installation successfully.

![圖片](https://user-images.githubusercontent.com/45706135/177124266-1e126b57-7161-42c1-9415-cf2c47e032ca.png)

# 4. Enter virtual environment `myenv310` in miniconda.
- Warning: By default, your environment is in `base`, you have to switch your environment to `myenv310` manually.
- Activate environment `myenv310`.

```
$ conda activate <myenv>
```
> conda activate myenv310
 
![圖片](https://user-images.githubusercontent.com/45706135/177126050-0aa9660c-eaa3-4860-af2b-b094f29dcf27.png)

# 5. Install necessary packages (for WPC Python driver) via `requirement.txt`
```
 $ pip install -r /path/to/requirements.txt
```
> pip install -r C:\Users\user\Desktop\requirements.txt

![圖片](https://user-images.githubusercontent.com/45706135/177126664-839649b0-b9a7-47fe-8a70-e557a36c1234.png)
![圖片](https://user-images.githubusercontent.com/45706135/177126855-44c253ec-b5a3-475a-9d5e-19959b91d893.png)

# 6. Check installed packages
```
 $ pip list
```

![圖片](https://user-images.githubusercontent.com/45706135/177127621-3cfb31aa-0556-4fac-bb62-393724362692.png)
