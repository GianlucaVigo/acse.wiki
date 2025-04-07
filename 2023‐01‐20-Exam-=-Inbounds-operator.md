## New feature
This [exam](https://github.com/GianlucaVigo/acse/tree/23-01-20) is requesting the definition of the **inbounds operator**

## How does the feature work?
The inbounds operator checks if an array element exists or not before performing an assignment: so it basically verifies if the index, of the specified array, is within bounds. Its syntax is the below one:

>  **inbounds(_destination_ = _source_)**
---
If:
* the LEFT-hand side is **not** a scalar variable
* the RIGHT-hand side is **not** an array element

Then:
* THE COMPILATION WILL FAIL
---
If:
* the inbounds condition is satisfied

Then:
* the operator copies the array element to the scalar
* returns 1

Otherwise:
* no copy is performed
* returns 0
---
## Code example
```c
int v, i, a[5];

a[0]=8;
a[1]=6;
a[2]=9;
a[3]=4;
a[4]=7;


if (inbounds(v = a[0])){
  write(1);    // v = a[0], writes 1
} else {
  write(2);
}

write(inbounds(v = a[-1+v]));    // check fails, writes 0

i = 2;
while(inbounds(v = a[i])) {      // the loop writes 9, 4, 7
  write(v);
  i = i + 1;
}
```

## Resolution
**scanner.l**

I need to include the ternary operator new tokens: in particular the question mark (?) and the colon (:), so that they can be recognized.

```c
"?"                       { return QUESTION; }
":"                       { return COLON; }
```
whenever in a program the scanner sees ? or :, it returns QUESTION and COLON respectively.

**parser.y**

In the parser file there will be the majority of the work.

1. token declaration

```c
%token QUESTION COLON
```

2. associativity and precedence

```c
%left QUESTION COLON

%left OROR
%left ANDAND
%left OR_OP
%left XOR_OP
%left AND_OP
%left EQ NOTEQ
%left LT GT LTEQ GTEQ
%left SHL_OP SHR_OP
%left PLUS MINUS
%left MUL_OP DIV_OP MOD_OP
%right NOT_OP
```

where 'left' is indicating the associativity and the 'rank/position' instead the precedence: so the lowest (going top-down: from lowest to highest).

3. Since the ternary operator is indeed an operator, not a new statement to add, we need to expand the **exp** clause.

```c
exp
  : NUMBER
.
.
  | exp QUESTION exp COLON exp
  {
    //the operator value that will be returned must be stored always in the $$ register
    $$ = getNewRegister(program);

    //labels creation:
    //one for the ELSE part
    t_label *Else = createLabel(program);  
    //one for the END of the program
    t_label *End = createLabel(program);

    //check the value of the first exp: 0(false) -jump-> Else label, 1(true) -> next instr.

    //$1 register holds the exp1 value
    //REG_0 is a special register containing 0 (zero)
    genBEQ(program, $1, REG_0, Else);

    //TRUE case: exp2 will be returned
    //$3 register holds the exp2 value
    genADDI(program, $$, $3, 0);

    //the value in $$ is the correct one so I can jump at the end of the program
    genJ(program, End);

    //FALSE case (after the :)
    assignLabel(program, Else);

    //$5 register holds the exp3 value
    //exp3 will be returned
    genADDI(program, $$, $5, 0); 

    //end of the program
    assignLabel(program, End);
  }
```
## Visual Representation

![250117_Visual](https://github.com/user-attachments/assets/529ec671-81ea-42b3-84d8-35ef6f834760)

## Testing

1) run the command `make all` in order to let the compiler be aware about the new features/modifications

2) added the [tests/ternary/ternary.c](https://github.com/GianlucaVigo/acse/wiki/2025%E2%80%9001%E2%80%9017-Exam-=-Ternary-operator#code-example) file

3) run the command `./bin/acse ./tests/ternary/ternary.c -o ./tests/ternary/ternary.asm` to translate c code into assembly

4) run the command `./bin/asrv32im ./tests/ternary/ternary.asm -o ./tests/ternary/ternary.o` to translate assembly file into an object one

5) run the command `./bin/simrv32im ./tests/ternary/ternary.o` to run the object file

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