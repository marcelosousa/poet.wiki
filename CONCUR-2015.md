# Unfolding-based Partial Order Reduction

Unfolding-based Partial Order Reduction was the first version of **POET** awarded the best paper at the conference CONCUR in 2015. The paper is available [here](http://drops.dagstuhl.de/opus/volltexte/2015/5363/)! Below are the instructions to reproduce **POET's** results presented in the paper.

## Installation
**POET** can be installed at least up to GHC-8.0.1. 

To install **POET** follow the steps:

1. Install the [Haskell Platform](https://www.haskell.org/platform/). 
  
   Test that your installation was successful by running the commands `ghc`, `cabal`, and `happy`.

2. Install the first release of **POET's** front-end called **simple-c** which can be found [here](https://github.com/marcelosousa/simplec/releases/tag/1.0)

3. Install the first release of **POET** which can be found [here](https://github.com/marcelosousa/poet/releases/tag/1.0)

If you simply interested in running **POET** the [first release](https://github.com/marcelosousa/poet/releases/tag/1.0) also contains binaries for _OS X 10.10.2_ and _ubuntu 18_.

## Reproducing experimental results

The benchmarks used by **POET** can be found in the repository [con-benchmarks](https://github.com/marcelosousa/con-benchmarks).
The particular benchmarks used in the CONCUR 2015 paper are [here](https://github.com/marcelosousa/con-benchmarks/tree/master/concur15).
This directory contains a spreadsheet with the results.
Since the poet front-end is still experimental and does not accept the standard C language, for each benchmark there is a version for [poet](https://github.com/marcelosousa/con-benchmarks/tree/master/concur15/poet) and another for [nidhugg](https://github.com/marcelosousa/con-benchmarks/tree/master/concur15/nidhugg).

Both directories contain bash scripts to reproduce the experiments as well as the logs with the information used in the paper. If you are running poet on _OS X_, you should use this [script](https://github.com/marcelosousa/con-benchmarks/blob/master/concur15/poet/run_osx.sh) because of a difference in the _argcmd library_.

## More information about this version of **POET**

### Front-end details

The front-end is composed of two stages: 
 1. Parser: 
  *  Parses the C file into the AST of the Haskell package language-c
  *  Transforms the AST of language-c into the AST of simple-c
  *  Transforms the simple-c AST into a more convenient AST that contains the following statements:
     - Assignments 
     - Conditionals: if-then and if-then-else
     - Goto: unconditional jumps
     - Function calls to the POET API
     Furthermore, expressions can only contain one global identifier.

 2. Converter:
  *  Converts the restricted simple-c AST to the model of computation.
  *  Computes the independence relation based on Read Write sets.
