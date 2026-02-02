# OpenCV Red Detection (C++ & MinGW)

A simple C++ starter project that opens the webcam and detects if Red is in the webcam picture, a green square will box around red.
Once Red is detected, the terminal will display STOP otherwise will display go


![Example Image](redtestpic.png)
## How to Build and Run

Follow these steps to compile your code and launch the application.

### 1. Build the Project
1. Open the **`Stopsign.cpp`** file in VS Code.
2. Press `Ctrl + Shift + B` on your keyboard.
3. Check the **Terminal** window at the bottom. It should say:
   `Build finished successfully.`



### 2. Run the Application
You can run the program directly from the VS Code terminal.

**For PowerShell (Default):**
```powershell
.\Stopsign.exe
```
## Configuration Files

These files are located in the `.vscode/` folder and are essential for the compiler and editor to recognize OpenCV.

### 1. tasks.json
This file tells VS Code how to run the `g++` compiler with the correct OpenCV linking flags.

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "type": "cppbuild",
            "label": "C/C++: g++.exe build active file",
            "command": "D:\\mingw\\ucrt64\\bin\\g++.exe",
            "args": [
                "-fdiagnostics-color=always",
                "-g",
                "${file}",
                "-o",
                "${fileDirname}\\${fileBasenameNoExtension}.exe",
                "-I", "D:/mingw/ucrt64/include/opencv4",
                "-I", "D:/mingw/ucrt64/include",
                "-L", "D:/mingw/ucrt64/lib",
                "-lopencv_core",
                "-lopencv_imgproc",
                "-lopencv_imgcodecs",
                "-lopencv_highgui",
                "-lopencv_videoio"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```
### 3. c_cpp_properties.json
This file manages **IntelliSense**. It ensures that VS Code can find the OpenCV headers so you get autocomplete suggestions and no red error squiggles while writing code.

```json
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "${workspaceFolder}/**",
                "D:/mingw/ucrt64/include/opencv4",
                "D:/mingw/ucrt64/include"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE"
            ],
            "compilerPath": "D:/mingw/ucrt64/bin/g++.exe",
            "cStandard": "c17",
            "cppStandard": "gnu++17",
            "intelliSenseMode": "windows-gcc-x64"
        }
    ],
    "version": 4
}
```

