# Roadef2022

Source code and solutions of **Team S46** for the [ROADEF/EURO Challenge 2022](https://roadef.org/challenge/2022/en/), proposed by Renault: transporting car parts from suppliers to plants at minimum transportation and inventory cost, while loading every truck in three dimensions under stacking, multi-stop and axle-weight constraints.

The program is a matheuristic written in C++. It

1. splits the instance into independent components, and the largest ones further by date,
2. assigns items to trucks with integer linear models solved with CPLEX,
3. packs each truck with a randomized constructive heuristic, and feeds the result back to the assignment,
4. applies a local search, and repeats until the time limit.

## Contents

- [Get the code](#get-the-code)
- [Requirements](#requirements)
- [Compile](#compile)
- [Run](#run)
- [Input and output files](#input-and-output-files)
- [Check a solution](#check-a-solution)
- [Repository layout](#repository-layout)
- [Authors](#authors)
- [License](#license)

## Get the code

The `Solutions` folder takes about 7 GB on disk. To download only the source code (about 1 MB) and one instance:

```bash
git clone --filter=blob:none --sparse https://github.com/FranciscoParrenoTorres/Roadef2022.git
cd Roadef2022
git sparse-checkout add Solutions/instanciasX/PA   # small instance, 123 items
```

For everything, use a normal `git clone`.

## Requirements

- Linux, 64 bits
- GCC and G++ 8 or later, with OpenMP, and `make`
- [IBM ILOG CPLEX Optimization Studio](https://www.ibm.com/products/ilog-cplex-optimization-studio) with the C++ (Concert) libraries. The makefile is set up for version 22.1.1. The free Community Edition limits the size of the models, so real instances need a full or academic license.
- Java, only to run the official solution checker

## Compile

The makefile looks for CPLEX in `/opt/ibm/ILOG/CPLEX_Studio2211`. If yours is elsewhere, change the path first:

```bash
sed -i 's#/opt/ibm/ILOG/CPLEX_Studio2211#/path/to/your/CPLEX_Studio#g' makefile
```

Then, from the folder with the source code:

```bash
make clean NUM=17
make NUM=17
```

This creates `TeamS46_17.exe` (a Linux executable, despite the extension) in the **parent** folder. `NUM` is only a label for the file name. The algorithm is chosen when running, with `-Tipo`.

## Run

```bash
cd ..
./TeamS46_17.exe -InputFile ./Roadef2022/Solutions/instanciasX/PA/ -Tipo 17 > PA_17.log
```

`-InputFile` is the folder of the instance and **must end in `/`**. The results are written to that same folder, so this example replaces the solution of the repository. To keep it, create another folder and add `-OutputFile`:

```bash
mkdir -p out/PA
./TeamS46_17.exe -InputFile ./Roadef2022/Solutions/instanciasX/PA/ -OutputFile ./out/PA/ -Tipo 17 > PA_17.log
```

| Option | Meaning | Default |
| --- | --- | --- |
| `-InputFile` | Folder with the three input files, ending in `/` | current folder |
| `-OutputFile` | Existing folder for the results, ending in `/` | same as `-InputFile` |
| `-Tipo` | Version of the algorithm (see below). It is also the random seed and the suffix of the output files | 13 |

The program also accepts `-Time`, `-Seed`, `-NThreads` and `-Optimizer`, but they have no effect in this version. CPLEX uses up to 8 threads, set in the code.

### Versions of the algorithm

| `-Tipo` | Version |
| --- | --- |
| **17** | Final hybrid algorithm. **Use this one.** |
| 117 | Same as 17, with 4 times its running time |
| 217 | Same as 17, with 8 times its running time |
| 1001 to 1020 | Same as 17, with other random seeds |
| 11 to 16 | Earlier variants of the coordination between assignment and packing |

The running time depends on the `timelimit` value in `input_parameters.csv`. To change it, edit that file. The program stops earlier if it proves that the solution cannot be improved, or after 100 iterations.

The program returns exit code 1 when it ends normally, so do not treat it as an error in scripts.

## Input and output files

All the files are text files separated by `;`. The format is the one defined in the [challenge](https://roadef.org/challenge/2022/en/sujet.php).

**Input**, in the folder of the instance:

| File | Content |
| --- | --- |
| `input_items.csv` | Items: supplier, plant, product, dimensions, weight, stackability, time window and inventory cost |
| `input_trucks.csv` | Planned trucks: route, arrival time, dimensions, weight limits, axle data and cost |
| `input_parameters.csv` | Weights of the inventory and transportation costs, cost of an extra truck and time limit in seconds |

**Output**, where `N` is the value of `-Tipo`:

| File | Content |
| --- | --- |
| `output_itemsN.csv` | Truck, stack and position of each item |
| `output_stacksN.csv` | Truck and position of each stack |
| `output_trucksN.csv` | Loaded length, weight, volume and axle weights of each truck used |

In the current folder, the program also creates `instances_<set>_<instance>_N.csv`, which is the input of the checker, and adds a line to `Resultados.txt`. The last line of the log has the instance, the transportation cost, the inventory cost, the total cost, the number of iterations and the time in seconds.

The total cost is

```
transportation weight × transportation cost + inventory weight × inventory cost
```

## Check a solution

The official checker is not included. Download it from the [challenge website](https://roadef.org/challenge/2022/en/instances.php) and put `CheckerChallenge-1.10.0.jar` in the folder where you run the program. On Linux the program does not run the checker: it prints the command at the end of the log. For the example above:

```bash
java -Xmx4g -DLOG_FILENAME="logs/logchecker" -Dlogback.configurationFile=logback.xml \
     -jar ./CheckerChallenge-1.10.0.jar instances_X_PA_17.csv
```

It writes `reportN.csv`, with the transportation cost, the inventory cost and the objective function. The message `Error al abrir el archivo report.csv` in the log only means that the checker has not been run yet.

## Repository layout

| Path | Content |
| --- | --- |
| `renault.cpp` | Main program: options, decomposition and main loop |
| `leer_datos.cpp`, `kosaraju.cpp` | Reading the data, writing the solution and connected components |
| `Problema.cpp`, `Subproblema.cpp` | The instance and its components, including the packing heuristic |
| `modelo.cpp`, `relaxfix.cpp` | Integer models and their coordination with the packing |
| `BusquedaLocal.cpp` | Local search |
| `truck.cpp`, `item.cpp`, `*.h` | Data structures |
| `utilidades.cpp`, `bouknap.c` | Knapsack problem |
| `Solutions/` | Instances of sets C and X with our solutions. See its [Readme](Solutions/Readme) |

`BusquedaAdaptativa.cpp`, `relaxfix_2051.cpp`, `comprobaciones.cpp` and `item_modelo.cpp` are not used by the makefile.

## Authors

Team S46:

- Francisco Parreño (francisco.parreno@uclm.es)
- Maria Teresa Alonso
- Ramon Alvarez-Valdes

## License

**Commercial use is not allowed.** This work is under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0](LICENSE) license (CC BY-NC-SA 4.0):

- You may use, share and modify it only for noncommercial purposes.
- You must credit the authors, link to this repository and to the license, and say whether you made changes.
- If you share a derivative work, you must say that it is based on this one and use this same license, so it cannot be used commercially either.

`bouknap.c`, by David Pisinger, has its own terms: academic, non-commercial purposes only. The instances belong to the organizers of the challenge. CPLEX and the checker have their own licenses.
