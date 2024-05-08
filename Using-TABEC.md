This section provides a small guide on how to use the four tools currently available in TABEC.<br>
To use them, first navigate in the ```executables``` folder in your actual TABEC installation path.<br>
Next, you can run an executable by using the relative ```./runnable_name``` Unix command (here you can also specify additional command line options).

It is worth to notice that in every TABEC’s tool, command line options can be specified in any order. The only restriction is that options’ arguments need to be specified right after the relative option (e.g., when specifying the input directory path). Command-line options can also be omitted.

In the following, please stick to the execution options as shown in this wiki, since in the current version no side-checks are performed to see if wrong command line arguments are given.<br>

### :book: Index
- [The converter](#The-converter)
- [The grapher](#The-grapher)
- [The checker](#The-checker)
- [The tester](#The-tester)

# The converter
This tool converts TAs descriptions from UPPAAL's syntax to tChecker's syntax.<br>
The converter can be called using the following command:
```bash
$ ./converter -src /path/to/input/dir -dst /path/to/output/dir -nrt -jsn
```
The meaning of the options used in this command is the following:
* ```-src /path/to/input/dir``` specifies the input directory from which to take ```.xml``` files. If omitted, the default input directory embedded in TABEC is used.
* ```-dst /path/to/output/dir``` specifies the output directory where ```.tck``` files are written. If omitted, the default output directory embedded in TABEC is used.
* ```-nrt``` translates only TAs satisfying the nrt property.
* ```-jsn``` prints the JSON intermediate representation of the given TAs on screen.

When launched, all ```.xml``` files in the chosen source directory will be converted in ```.tck``` files in the chosen output directory.<br>
If the options ```-src /path/to/input/dir``` and ```-dst /path/to/output/dir``` are not given, the source ```.xml``` files must be inserted in the ```inputFiles``` folder, while relatives outputs will be found in the ```outputFiles``` folder.

# The grapher

This tool takes an ```.xml``` representation of a TA as input (typically obtained from Uppaal) and generates a ```.dot``` file as output which, thanks to the open-source graph visualization software [Graphviz](https://graphviz.org), is converted into a more understandable ```.pdf``` representation.

It is possible to run the grapher tool with two different behaviors. The first one is obtained using the following shell command:
```
$ ./grapher -src /path/to/input/dir
```
The meaning of the options used in this command is the following:

* ```-src /path/to/input/dir``` specifies the input directory from which to take ```.xml``` files. If omitted, the default input directory embedded in TABEC is used.

When this call to the grapher is invoked, all the ```.xml``` files contained in the specified input directory are transformed in ```.pdf``` files inside the default ```.pdf``` output directory embedded in TABEC. Another possibility consists of calling the grapher as follows:
```
$ ./grapher -rfd
```
The meaning of the options used in this command is the following:

* ```-rfd``` if set, the grapher only translates all ```.dot``` files contained in the dedicated ```.dot``` directory embedded in TABEC.

This latter execution modality is particularly useful when no ```.xml``` file is provided. A typical scenario in which this happens is when TAs are randomly generated.

# The checker

Once a TA model is converted in the ```.tck``` format, its emptiness can be checked: this is the responsibility of the checker tool.<br>
The checker tool can be run by executing the following command:
```
$ ./checker -dst /path/to/tcks/dir -lns /path/to/tck-liveness/dir -cls -all
```
The meaning of the options used in this command is the following:
* ```-dst /path/to/tcks/dir``` path to the directory where ```.tck``` files are taken as input. If omitted, the default ```.tck``` files input directory embedded in TABEC is used.
* ```-lns /path/to/tck-liveness/dir``` path to the directory in which the tck-liveness executable is contained (in tChecker this corresponds to the ```bin``` folder). If omitted, the path specified during the build of TABEC is used.
* ```-cls``` clears directories used to store computation results while executing the checker.
* ```-all``` the computation is not terminated when the first parameter’s value leading to a Büchi acceptance condition is found, but it continues to check all the other possible parameter’s values.

# The tester

This tool allows to create (either manually or automatically) TAs descriptions using tiles, subsequently gathering results about language emptiness, resource usage, and parameter's interval forecasting.<br>
It can be called using the following command:
```
$ ./tester -tst t -sup s -nbt n -lns /path/to/tck-liveness/dir -atc -bds -all
```
The meaning of the options used in this command is the following:
* ```-tst t``` specifies to generate a string in the strict version of Tl0 by performing a total number of productions equal to ```t```.
* ```-sup s``` specifies the max number ```s``` of locations a randomly-generated tile will have.
* ```-nbt n``` specifies the number ```n``` of tests randomly generated and executed by the tester. If the given value of ```n``` is equal to 0, an interactive prompt allows the manual insertion of a Tl0 string.
* ```-lns /path/to/tck-liveness/dir``` path to the directory containing the tck-liveness executable (in tChecker this corresponds to the ```bin``` folder). If omitted, the path specified during the build of TABEC is used.
* ```-atc``` the checker automatically runs after the random test generation has finished.
* ```-bds``` used to print all the parameter intervals found when executing tests.
* ```-all``` the computation is not terminated when the first parameter’s value leading to a Büchi acceptance condition is found, but it continues to check all the other possible parameter’s values.

Notice that to manually generate tiles, you have to supply a command having ```-nbt``` argument equal to 0, like the following example:
```
$ ./tester -tst 1 -sup 5 -nbt 0 -bds -atc
```

***

<a href="https://github.com/andreamanini98/TABEC/wiki/Building-tiles-and-tiled-TAs">
    <button>Prev</button>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TABEC/wiki/Summary-on-outputs">
    <button>Next</button>
</a>

