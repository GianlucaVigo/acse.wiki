## New feature
This [exam](https://github.com/GianlucaVigo/acse/tree/24-02-13) is requesting the definition of the **pick operator**

## How does the feature work?

Examples:

The tri operator has the following syntax:

>

in which:

Moreover:

## Code example


## Resolution
**scanner.l**

I need to include the **pick** operator new token: in particular the pick token, so that it can be recognized.

`""                       { return ; }`

whenever in a program the scanner sees **pick**, it returns ?.

**parser.y**

In the parser file there will be the majority of the work.

1. token declaration

`%token `

2. Since the TRI operator is indeed an operator, not a new statement to add, we need to expand the **exp** clause.

`exp`

`: NUMBER`

`...`

`| TRI_OP LPAR exp RPAR` _//the structure of the tri operator_

`{`

`$$ = getNewRegister(program);` _//the operator value that will be returned must be stored always in the $$ register_

`genADDI(program, $$, REG_0, 0);` _//initialize the result to return to zero_

`t_label *l_End = createLabel(program);` _//label pointing to the end of the operator program_

_//jump to the l_End label, if exp <= zero_

`genBLE(program, $3, REG_0, l_End);`

_//new temporary register_

`t_regID tmp = getNewRegister(program);`

_//n = exp, tmp = n + 1_

`genADDI(program, tmp, $3, 1);`

_//Tn = n*(n+1)_

`genMUL(program, $$, $3, tmp);`

_//Tn = [n*(n+1)]/2_

`genDIVI(program, $$, $$, 2);`

`assignLabel(program, l_End);` _//end of the operator_

`}`

## Visual Representation



## Testing

1) run the command `make all` in order to let the compiler be aware about the new features/modifications

2) added the [tests/tri/tri.c](https://github.com/GianlucaVigo/acse/wiki/2024%E2%80%9007%E2%80%9004-Exam-=-Tri-operator#code-example) file

3) run the command `./bin/acse ./tests/tri/tri.c -o ./tests/tri/tri.asm` to translate c code into assembly

4) run the command `./bin/asrv32im ./tests/tri/tri.asm -o ./tests/tri/tri.o` to translate assembly file into an object one

5) run the command `./bin/simrv32im ./tests/tri/tri.o` to run the object file

6) see the results


## NB

* there's no explicit method that gives the possibility to store a value of a register into an other one, so that's why when we need to store in the result register ($$) the value contained in, for instance, register 5 ($5), we perform an ADDI/ADD operation in which one addend is 0/REG_0 and the second one $5.

> `$$ = $5 + REG_0 (or 0)`

* here's an image to show how the register naming works:



* labels require first the **creation**

> `LABELNAME = createLabel(program)`

 then the **assignment**

> `assignLabel(program, LABELNAME)`