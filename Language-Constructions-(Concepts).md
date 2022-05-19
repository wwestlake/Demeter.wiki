# Language Constructs

## General capabilities
1. Everything is an expression
1. FUnctions must return a value
1. There is no such thing as NULL
1. Expressions that perform side-effects of any kind are marked meth side-effects tag of some kind
1. Functions are first-class citizens and can be:
    - Passed to other functions as values
    - Partially applied parameters (curried function property)
    - Lambda expressions
1. Objects are just structures with functions
1. Interfaces are structures with function declarations and no implementation
1. Interfaces may contain some implementation
1. Metadata
    - Builtin metadata on all types with type information
    - Custom metadata definitions
1. A reflection system that uses metadata to resolve types and information about those types
1. Metaprogramming (generics)
    - Type constraints on generic parameters
    - Type categories (Number float, int, etc.)
1. Imperative programming model
1. Comments using  /* bl;ock */ or // line comments
## Syntax

1. Functions
    ```
    // Define a function
    let myFunction a b -> int = a + b

    // BNF
    function_def: 
LET identifier param_list RIGHT_ARROW type EQ expression 

    // imperative form
    [meta: allow-side-effects]
    let myFunction someUrl someJasonData -> JSON = imp{
        let data = callWeb someURL someJasonData;
        let result = process data
        return result;
    }

    // BNF
    function_def:
          | LET identifier param_list RIGHT_ARROW type EQ IMP OPEN_BRACE code_list CLOSE_BRACE
    ```
    


1. Function call


