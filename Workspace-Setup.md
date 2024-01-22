## Dependencies
You need the following packages to start developing:
- gtkmm-4.0
- python 3.11
- pybind11
- cmake3.10
- pkgconfig

### Windows
For windows you need [MSys2](https://www.msys2.org/) to build and run the project. Install the aforementioned packages in the MinGW64 configuration of MSys using pacman as:
```
> pacman -S mingw-w64-x86_64-cmake
> pacman -S mingw-w64-x86_64-pkgconfig
> pacman -S mingw-w64-x86_64-python
> pacman -S mingw-w64-x86_64-pybind11
> pacman -S mingw-w64-x86_64-gtkmm-4.0
```

I highly recommend using the new Windows Terminal as it lets you have multiple configurations and tabs in a single window.
Having gcc/g++ is a given, if, for some reason your Msys installation didn't automatically add it, install it as well.

Now navigate to the local repo in your msys instance and run `exec.sh` to build and run the project. If everything went well the app should start running.

### Linux
TODO

### MacOS
TODO
