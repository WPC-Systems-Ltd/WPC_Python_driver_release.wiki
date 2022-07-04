# Introduction miniconda
 - Use miniconda to control Python version. mini represents simplified version.
 - Install other packages via pip in miniconda.

# Install miniconda
 - Link: https://docs.conda.io/en/latest/miniconda.html
 - Choose Miniconda3 Windows 64-bit with Windows platform.
![圖片](https://user-images.githubusercontent.com/45706135/177120549-55436fbf-3e1e-4cfe-9c46-8376a253af47.png)

# Open miniconda
- Please run as administrator.

![圖片](https://user-images.githubusercontent.com/45706135/177121424-f2b7f50b-d171-41ab-9d16-1807be6e9277.png)

# Create virtual environment in miniconda 

```
$ conda create --name <myenv> python=<a.b>  
```
   - `<myenv>`your environment name, `<a.b>`is python version
   - I want to create myenv310 and python version is 3.10 which i would like to install in myenv310.

> For example, $ conda create --name myenv310 python=3.10

![圖片](https://user-images.githubusercontent.com/45706135/177123923-30cfeb78-5dd4-4b5d-835a-21f4fdaefb98.png)

- Please type `y` in console, and it will proceed installing environment.

![圖片](https://user-images.githubusercontent.com/45706135/177123986-16438432-647e-4ac3-b55e-711555eaa661.png)

- If you see this image, it represented installment successfully.

![圖片](https://user-images.githubusercontent.com/45706135/177124266-1e126b57-7161-42c1-9415-cf2c47e032ca.png)

# Enter virtual environment `myenv310` in miniconda 
- Warning, your environment is in base now, please switch your environment `myenv310`
- Enter environment：

```
$ conda activate <myenv>
```
> For example, $ conda activate myenv310
 
![圖片](https://user-images.githubusercontent.com/45706135/177126050-0aa9660c-eaa3-4860-af2b-b094f29dcf27.png)

# Install packages via requirement.txt
```
 $ pip install -r /path/to/requirements.txt
```
> For example, $ pip install -r C:\Users\user\Desktop\requirements.txt

![圖片](https://user-images.githubusercontent.com/45706135/177126664-839649b0-b9a7-47fe-8a70-e557a36c1234.png)
![圖片](https://user-images.githubusercontent.com/45706135/177126855-44c253ec-b5a3-475a-9d5e-19959b91d893.png)

# Check installed packages
```
 $ pip list
```

![圖片](https://user-images.githubusercontent.com/45706135/177127621-3cfb31aa-0556-4fac-bb62-393724362692.png)
