It is convenient to give a tree-like description of the folder structure used by TABEC to store results.<br>
All the outputs can be found in the ```outputs``` directory, which has the following tree structure:
```
outputs
├── logs
│   ├── outputFilesForCheckingLogs
│   ├── testingResourceUsage
│   └── testingResults
│       ├── ParametersBounds.txt
│       ├── ResourceUsages.txt
│       └── Results.txt
├── outputDOTs
├── outputFiles
├── outputFilesForChecking
└── outputPDFs
```
The content of each sub-directory is:

* ```logs``` contains subdirectories for logging purposes. In particular:
  * ```outputFilesForCheckingLogs``` contains logs generated when checking various cases of the parameter's value.
  * ```testingResourceUsage``` contains resource utilization reports for each iteration of TABEC's algorithm.
  * ```testingResults``` contains three different ```.txt``` files:
    * ```ParametersBounds.txt``` contains the interval(s) in which the parameter is forced.
    * ```ResourceUsages.txt``` contains a summary on the resources used by TABEC and tChecker.
    * ```Results.txt``` contains a summary on TABEC's execution.
* ```outputDOTs``` contains the ```.dot``` representation of the original TAs.
* ```outputFiles``` contains the ```.tck``` representation of the original TAs.
* ```outputFilesForChecking``` contains some ```.tck``` files used by the tool in order to check the emptiness by varying TAs' parameter.
* ```outputPDFs``` contains the ```.pdf``` representation of the original TAs.

***

<a href="https://github.com/andreamanini98/TABEC/wiki/Using-TABEC">
    <button>Prev</button>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TABEC/wiki/Minor-things">
    <button>Next</button>
</a>