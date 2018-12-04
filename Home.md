Welcome to the lemon-dd wiki!

**This page is currently under construction**

### What is this?
LEMON is a library for Edge-valued MONoid-based decision diagrams. Decision diagrams are a data structure which is commonly used in various areas of Artificial Intelligence. For more information refer to the [section on decision diagrams](./EVMDDs).

### How can I use this?
There are three common use cases.

#### Use the lemon executable to play around with EVMDDs
The [Usage](./Usage) section explains how to generate and view EVMDDs for different types of functions. 

#### Use it as a library to create decision diagrams
The [common library functions](./common-functions) section explains how to use LEMON as a library in your project to generate and use EVMDDs.

#### Create your own types of EVMDDs
One unique selling point of LEMON is the ability to generate your own type of EVMDD by implementing the underlying specialization of the Monoid class. The [expert library functions](./expert-functions) section explains how to do this in detail.

### Caveats
There are some caveats when using this library to work in your code. Most of these are documented in the issue section, but the most important ones are also mentioned here:

#### User-defined operators

#### Managing memory and memory consumption
See issue [#4](../issues/4) and [#5](../issues/5).
Most applications with decision diagrams construct a decision diagram and modify it during runtime, often resulting in the generation of very large decision diagrams. A major factor in making this process efficient and fast is to reduce the memory footprint of a decision diagrams and to manage the memory efficiently.

In our own research during the development of LEMON, we were mostly concerned with the generation and subsequent evaluation of decision diagrams, and not necessarily in their modification. Therefore the library currently lacks a garbage collection and does not efficiently handle memory consumption. While we hope to solve this issue rather soon, we want to refer to two other libraries which are also often used in research and better suited for subsequent modification of large decision diagrams:

- The [Meddly](https://meddly.sourceforge.io/) library supports several types of decision diagrams, including edge-valued multi-valued decision diagrams (EV+MDD).
- The [CUDD](https://github.com/ivmai/cudd) package supports binary decision diagrams (BDDs), algebraic decision diagrams (ADDs), and Zero-Suppressed BDDs (ZDDs). The package is one of the most sophisticated decision diagram libraries and is used for research in various areas of computer science. 

#### Exploiting additivity of operators

### For developers
If you want to contribute to the LEMON project, please read [the corresponding wiki section](./for-developers)






