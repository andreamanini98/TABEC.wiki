This section provides a small guide on how to use the four tools currently available in TABEC.<br>
To use them, first navigate in the ```executables``` folder in your actual TABEC installation path.<br>
Next, you can run an executable by using the relative ```./runnable_name``` Unix command (here you can also specify additional command line options).

It is worth to notice that in every TABEC’s tool, command line options can be specified in any order. The only restriction is that options’ arguments need to be specified right after the relative option (e.g., when specifying the input directory path). Command-line options can also be omitted.

In the following, please stick to the execution options as shown in this wiki, since in the current version no side-checks are performed to see if wrong command line arguments are given.<br>

# Index
- [The converter](#The-converter)
- [The grapher](#The-grapher)



# The converter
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

• ```-rfd``` if set, the grapher only translates all ```.dot``` files contained in the dedicated ```.dot``` directory embedded in TABEC.

This latter execution modality is particularly useful when no ```.xml``` file is provided. A typical scenario in which this happens is when TAs are randomly generated.

