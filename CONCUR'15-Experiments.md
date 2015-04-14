The C files can be found in the directory@: benchmarks/concur15/c/

## Front-end Notes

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

+ File      Front-end    Converter    Ad-hoc Validation (Execute)
+ apr_1.c   N            N            N
+ apr_2.c   N  
