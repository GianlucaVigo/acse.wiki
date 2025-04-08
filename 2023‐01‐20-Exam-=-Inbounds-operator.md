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

I need to include the inbounds operator new token INBOUNDS, so that it can be recognized. 

Notice that the = token is already declared because of the assignment operation.

```c
"inbounds"                       { return INBOUNDS; }
```
whenever in a program the scanner sees "inbounds", it returns INBOUNDS.

**parser.y**

In the parser file there will be the majority of the work.

1) token declaration

```c
%token INBOUNDS
```

2) Since the inbounds operator is indeed an operator, not a new statement to add, we need to expand the **exp** clause.

```c
exp
  : NUMBER
.
.
  | INBOUNDS LPAR var_id ASSIGN var_id LSQUARE exp RSQUARE RPAR
  { 
    // 1^ check: first variable_id must be a scalar variable
    if (isArray($3)){
      yyerror("First param must be a scalar variable");
      YYERROR;
    }

    // 2^ check: second variable_id must be an array
    if (!isArray($5)){
      yyerror("Second param must be an array");
      YYERROR;
    }

    // label creation -> end of the operator program
    t_label *end = createLabel(program);

    // result initialization to zero (FALSE by default)
    $$ = getNewRegister(program);
    genLI(program, $$, 0);

    // array size
    t_regID size = getNewRegister(program);
    genADDI(program, size, REG_0, $5->arraySize);

    // checks onn the array index
    genBGE(program, $7, size, end); // above the upper threshold -> end
    genBLT(program, $7, REG_0, end); // below zero -> end

    // valid assignment
    t_regID value = genLoadArrayElement(program, $5, $7);
    genStoreRegisterToVariable(program, $3, value);

    // return TRUE
    genLI(program, $$, 1);

    // end of the operator program
    assignLabel(program, end);
  }
```
## Visual Representation

![230120-Visual](https://github.com/user-attachments/assets/d43150a6-8eeb-4c99-8b21-3496116a5173)

## Testing

1) run the command `make all` in order to let the compiler be aware about the new features/modifications

2) added the [tests/inbounds/inbounds.c](#code-example) file

3) run the command `./bin/acse ./tests/inbounds/inbounds.c -o ./tests/inbounds/inbounds.asm` to translate c code into assembly

4) run the command `./bin/asrv32im ./tests/inbounds/inbounds.asm -o ./tests/inbounds/inbounds.o` to translate assembly file into an object one

5) run the command `./bin/simrv32im ./tests/inbounds/inbounds.o` to run the object file

6) see the results

![230120_Result](https://github.com/user-attachments/assets/ef53dd43-0ca9-420f-b56e-d26d755df5d6)

## NB

* there's no explicit method that gives the possibility to store a value of a register into an other one, so that's why when we need to store in the result register ($$) the value contained in, for instance, register 5 ($5), we perform an ADDI/ADD operation in which one addend is 0/REG_0 and the second one $5.

> `$$ = $5 + REG_0 (or 0)`

* here's an image to show how the register naming works:

![230120-RegNums](https://github.com/user-attachments/assets/8592bdbc-a300-4ad2-9a6a-6ce924cea317)

* labels require first the **creation**

> `LABELNAME = createLabel(program)`

 then the **assignment**

> `assignLabel(program, LABELNAME)`

* isArray()

![immagine](https://github.com/user-attachments/assets/5233d588-7b7d-45f2-986c-c94b6289a0aa)

* RegToVar()

![immagine](https://github.com/user-attachments/assets/a3577cd5-a281-45b2-809c-d95355ab8732)

* genBGE()

![immagine](https://github.com/user-attachments/assets/706b44b1-6fc6-4f4f-9f84-5fb4c578002f)

* genBLT()

![immagine](https://github.com/user-attachments/assets/2d8b26a6-5163-427a-ac10-1270f641bfea)