# Generating EVMDDs
Before running the tool, you must [build](../Overview) it using the *build.py* script.

To construct EVMDDs, use the executable `lemon`, located at *builds/release32/bin/lemon*. From now on, this page assumes your working directory is builds/release32/bin.

After executing lemon you have to enter the following requirements:

### Variable Domain Size
Enter for each variable the domain size in the form of *var:size*, separated by spaces. **Not specifying every variable is an error.**

Example: if your EVMDD has 3 variables a,b,c and the domain of c is 3 and of a and b 2, then enter `a:2 b:2 c:3`.

### Variable Ordering
Enter the ordering relation between variables, separated by spaces. The first variable appears at the top of the EVMDD, the last variable at the bottom. Alternatively, you can leave this empty to automatically deduct a good ordering.

Example: if your EVMDD has 3 variables a,b,c and you want b to appear at the top and a at the bottom, then enter: `b c a`.

### Arithmetic Expression
If you **do not** want to generate an EVMDD (or the combination) for an arithmetic expression, leave this empty. For more information about specification of the grammar, see [here](expression-syntax).

Example: `a+(b*(2*c))`

### Conditional Effects
If you **do not** want to generate an EVMDD (or the combination) for conditional effects (which correspond to logical expressions), leave this empty. Otherwise, each conditional effect is entered in a separate line. For more information about specification of the grammar, see [here](expression-syntax).

Example:
```
[a&&b] -> !c
a -> d
[b||c] -> a==2
```
### Product EVMDD
If **both**, conditional effects and arithmetic expression, are provided, the product EVMDD is generated.

## Visualizing EVMDDs
Finally, you have to enter the filename of the visualization file (or leave it empty to automatically generate a name). We use the [.dot](https://en.wikipedia.org/wiki/DOT_(graph_description_language)) representation for simple visualization, which can be viewed with the `xdot` tool. To generate a PDF either use GraphViz (in Ubuntu call `dot`) or paste the .dot file into [webgraphviz](http://www.webgraphviz.com/).

Example (where $PFDVIEWER is the preferred pdf viewer):
```
Enter name of result file.
> evmdd
Writing conditional effect EVMDD
> xdot evmdd.dot
> xdot evmdd_quasi_reduced.pdf
> dot -Tpdf -O evmdd
> $PDFVIEWER evmdd.pdf
```

## Complete Example
```
> ./NumericCatamorph
Welcome to LEMon. This executable generates EVMDDs for arithmetic or logical expressions (as conditional effects) and saves them in .dot format.
Enter variable domain size in the following form: <var1>:<size> ... <var_n>:<size>
Example: a:2 b:4 c:3 d:4
> a:2 b:3
Enter top-down ordering relation between variables in the following form: <var_i> <var_j> ... <var_k>.
Example: b c d e a
> a b
Enter an arithmetic expression (press return to skip). For more information on arithmetic expressions we refer to the Wiki.
> a+b
Enter conditional effects. Press return once finished. For more information on conditional effects we refer to the Wiki.
> a->b
>
Enter name of result file.
> evmdd
Both EVMDD types requested: Writing product EVMDD.
> xdot evmdd.dot
> xdot evmdd_quasi_reduced.dot
```

## Using file input instead of terminal input
As with all Unix like systems you can also use a file instead of terminal input.
[example_input](https://github.com/geisserf/lemon-dd/blob/master/example_input) is a file which corresponds to the example above. To process this file, just call `./lemon < example_input`.