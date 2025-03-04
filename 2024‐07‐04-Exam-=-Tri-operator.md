## New feature
This [exam](https://github.com/GianlucaVigo/acse/tree/24-07-04) is requesting the definition of the **tri operator**

## How does the feature work?
Triangular numbers are integers that count objects arranged in a triangle. The value of the n_th triangular number is defined by the following equation:

> **T(n) = [n(n+1)]/2**

Examples:
* T(1) = 1
* T(2) = 3
* T(3) = 6
* T(4) = 10
* T(5) = 15
* ...

The tri operator has the following syntax:

>  **tri(_exp_)**

in which:
* _exp_: index of the triangular number to compute 

Moreover:
* the **tri** operator is applicable to to negative numbers, but it always returns zero.
> T(n <= 0) = 0

## Code example
`int i = 0;`

`while (i < 10) {`

> `write(tri(i + 1)); // print T_1, T_2, ..., T_10` 

> `i = i + 1;`

`}`

## Resolution
**scanner.l**

I need to include the **tri** operator new token: in particular the tri token, so that it can be recognized.

`"tri"                       { return TRI_OP; }`

whenever in a program the scanner sees **tri**, it returns TRI_OP.

**parser.y**

In the parser file there will be the majority of the work.

1. token declaration

`%token TRI_OP`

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

![250117_Visual](https://github.com/user-attachments/assets/529ec671-81ea-42b3-84d8-35ef6f834760)

## Testing

1) run the command `make all` in order to let the compiler be aware about the new features/modifications

2) added the [tests/tri/tri.c](https://github.com/GianlucaVigo/acse/wiki/2024%E2%80%9007%E2%80%9004-Exam-%3D-Tri-operator/_edit#code-example) file

3) run the command `./bin/acse ./tests/tri/tri.c -o ./tests/tri/tri.asm` to translate c code into assembly

4) run the command `./bin/asrv32im ./tests/tri/tri.asm -o ./tests/tri/tri.o` to translate assembly file into an object one

5) run the command `./bin/simrv32im ./tests/tri/tri.o` to run the object file

6) see the results

![250117_Results](https://github.com/user-attachments/assets/edfd5262-be39-42f1-9d1e-4999779d5b98)

## NB

* there's no explicit method that gives the possibility to store a value of a register into an other one, so that's why when we need to store in the result register ($$) the value contained in, for instance, register 5 ($5), we perform an ADDI/ADD operation in which one addend is 0/REG_0 and the second one $5.

> `$$ = $5 + REG_0 (or 0)`

* here's an image to show how the register naming works:
![250117_RegisterNumbering](https://github.com/user-attachments/assets/b7d5a744-00fa-4c9f-9e5e-d67c88c7b315)
* labels require first the **creation**

> `LABELNAME = createLabel(program)`

 then the **assignment**

> `assignLabel(program, LABELNAME)`