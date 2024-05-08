TABEC relies on the concepts of tiles and tiled TAs in order to randomly generate and test TAs.<br>
This section provides insights on how to create tiles used by TABEC.<br>
Please note that what follows in this section is also valid when building traditional TAs as well.<br>
Before proceeding, please install UPPAAL from its [website](https://uppaal.org).

The following is an example of a valid tile accepted by TABEC.<br>
An accepting location is denoted by a different color, manually assigned to it (any color different than the default one will work).<br>
An initial location is denoted by a double circle.
<p align="center">
<img src="https://github.com/andreamanini98/TABEC/blob/38b5213ce8bafa30bef75d19175a46676a794428/readmeStuff/1%20-%20tile.png" alt="tile" width="700"/>
</p>

First of all, start by creating the structure of the tile by placing locations and connecting them with transitions.<br>
Next, input and output locations must be specified. This can be done by editing the needed locations, as shown in the next image.
<p align="center">
<img src="https://github.com/andreamanini98/TABEC/blob/38b5213ce8bafa30bef75d19175a46676a794428/readmeStuff/2%20-%20initialloc_loc.png" alt="tile" width="400" />
</p>

In order to specify clock preconditions, the "Comments" section of the input location must also be edited adding the necessary clock preconditions.
<p align="center">
<img src="https://github.com/andreamanini98/TABEC/blob/38b5213ce8bafa30bef75d19175a46676a794428/readmeStuff/3%20-%20initialloc_comments.png" alt="tile" width="400" />
</p>

Guards and resets must also be specified for each transition as needed.
The keyword ```param``` is used to specify the presence of a parameter in a guard.
<p align="center">
<img src="https://github.com/andreamanini98/TABEC/blob/38b5213ce8bafa30bef75d19175a46676a794428/readmeStuff/4%20-%20transition_example.png" alt="tile" width="400" />
</p>

You also need to define the clocks' names that will be used in the tile.<br>
This can be done by adding their names in the Project -> Template -> Declarations section.
<p align="center">
<img src="https://github.com/andreamanini98/TABEC/blob/38b5213ce8bafa30bef75d19175a46676a794428/readmeStuff/5%20-%20clocks.png" alt="tile" width="700" />
</p>

Finally, the interval forced by the tile must be specified in the Project -> Declarations section.
<p align="center">
<img src="https://github.com/andreamanini98/TABEC/blob/38b5213ce8bafa30bef75d19175a46676a794428/readmeStuff/6%20-%20bounds.png" alt="tile" width="700" />
</p>

Once these steps have been correctly performed, you can now save the tile as an ```.xml``` file to be used by TABEC.

# Saving and using tiles

TABEC has a particular folder structure to automatically retrieve tiles to be used.<br>
In the current version, only three types of tiles are supported (see the cited work in [Home](https://github.com/andreamanini98/TABEC/wiki) for more information).<br>
The following is a tree-like representation of the tiles folder structure used in TABEC.
```
inputTiles
├── accTiles
├── binTiles
└── triTiles
```
Respectively, ```accTiles``` must contain only accepting tiles, ```binTiles``` must contain only binary tiles, and ```triTiles``` must contain only ternary tiles.

# Additional nrtTA design conventions

When designing TAs in UPPAAL, the following conventions must be respected:
* Clock declarations are written like: ```clock x, y, z;```.
* Guards are written like: ```x < 2 && y > 1```.
* Resets are written like: ```x = 0```.
* Invariants (not useful in TABEC) are written like: ```x < 2 && y == 1```.

Remember to keep blank spaces between clocks and other symbols if you then want to perform nrt condition detection.

***

<a href="https://github.com/andreamanini98/TABEC/wiki/How-to-install-TABEC">
    <button>Prev</button>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TABEC/wiki/Using-TABEC">
    <button>Next</button>
</a>
