To install TABEC, you first have to clone the entire repository in one folder in your PC. Next, to get the executables, navigate inside the aforementioned folder and perform the following commands from your favorite terminal:
```bash
  $ mkdir build
  $ cd build
  $ cmake -DTCHECKER_BIN_PATH="/path/to/tChecker/bin" ..
  $ make
```
Please be careful when performing the above commands, since the path to the tChecker executable will be retrieved from the path specified in the ```DTCHECKER_BIN_PATH``` variable (it is still possible to manually specify it afterwards by using a command-line option).<br>

Here, ```/path/to/tChecker/bin``` is the path to the ```bin``` folder of your actual tChecker installation (the folder containing the four executables provided by tChecker).<br>

Once the above steps have been completed, exit from the build directory by using the ```cd ..``` command. You will find the executables in the ```executables``` directory.

***

<a href="https://github.com/andreamanini98/TABEC/wiki">
    <button>Prev</button>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TABEC/wiki/Building-tiles-and-tiled-TAs">
    <button>Next</button>
</a>
