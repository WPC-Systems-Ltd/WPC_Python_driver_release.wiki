## Step 1: Take `Example_analog_input_on_demand` for example

<img src='https://user-images.githubusercontent.com/45706135/188555616-7d64f52b-6cac-4f91-bb1e-9820e83fc38b.JPG' width="800px"/>

There are `Material`, `UI_design` folders and `main.py` file in `Example_analog_input_on_demand` folder.

- `UI_design` folder contains `.ui` file.

- `Material` folder contains images and so on. 

```
Example_analog_input_on_demand 
├── Material
│   ├── WPC_Led_blue.png
│   ├── WPC_Led_gray.png
│   ├── WPC_Led_green.png
│   ├── WPC_Led_red.png
│   ├── WPC_switch_blue.png
│   ├── WPC_switch_gray.png
│   ├── WPC_trademark.jpg
├── UI_design
│   ├── example_GUI_AI_on_demand.ui
│   ├── Ui_example_GUI_AI_on_demand.py
├── main.py
```

> :warning: Do not change the `Material` folder name and put any subfolders in it, unless you know what you're doing.

## Step 2: Open a command window, and navigate to the directory where your .py file is located

<img src='https://user-images.githubusercontent.com/45706135/188555404-7b5232c8-b785-430c-94fb-41d6f913f5b2.JPG' width="800px"/>

## Step 3: Build EXE file with wpcEXEbuilder

```
$ wpcEXEbuilder your_program.py 
```

We generated our main.spec file by using wpcEXEbuilder main.py.

<img src='https://user-images.githubusercontent.com/45706135/188556622-a09c7d97-c8b7-4c03-af3e-a072fbe100ba.JPG' width="800px"/>

## Step 4: What we generate in it

<img src='https://user-images.githubusercontent.com/45706135/188771649-02dcffa1-6b7a-467a-990f-90bf65fcf3d4.JPG' width="800px"/> 

In the current directory, a bunch of new folders will be made. Here's what to do with them:

- Your executable file will be in folder "dist", and will be called main.exe.

- The folder "build" is unnecessary.

- Also, the file main.spec will be created.

```
Example_analog_input_on_demand 
├── build
│   ├── ...
│   ├── ...
├── dist
│   ├── main.exe
├── Material
│   ├── WPC_Led_blue.png
│   ├── WPC_Led_gray.png
│   ├── WPC_Led_green.png
│   ├── WPC_Led_red.png
│   ├── WPC_switch_blue.png
│   ├── WPC_switch_gray.png
│   ├── WPC_trademark.jpg
├── UI_design
│   ├── example_GUI_AI_on_demand.ui
│   ├── Ui_example_GUI_AI_on_demand.py
├── main.py
├── main.spec
```
## Step 5: You will get executable file `main.exe` in `dist` folder

#### Double click main.exe
<img src='https://user-images.githubusercontent.com/45706135/188778255-4b7453b3-8e98-4ca0-9bd4-7c9c9c25a618.JPG' width="800px"/>

#### It will show like that
<img src='https://user-images.githubusercontent.com/45706135/188778507-f6bb3b4c-72b2-4b1a-8cc6-be46958b688f.JPG' width="800px"/>

## Step 6: Change some arguments inside the main.spec file

If you want to modify something such as adding icon or picture, you can edit .spec file directly then use following command:

If you modify your main.py code, also use following command:  

```
$ pyinstaller main.spec
```
 