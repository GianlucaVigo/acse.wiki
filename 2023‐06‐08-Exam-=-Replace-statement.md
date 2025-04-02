## New feature
This [exam](https://github.com/GianlucaVigo/acse/tree/23-06-08) is requesting the definition of the **replace statement**

## How does the feature work?
The **replace** statement has the following syntax:

> **replace** (_array_, _exp1_, _exp2_);

Where:
- _array_: identifier of the array being modified by the statement
- _exp1_: expr whose value must be searched in the array
- _exp2_: new value that will be assigned to all the items found with the same value as _exp1_

NB:
* If no elements of the array have the same value of _exp1_, the array is left unchanged.
* If _array_ is not a valid array identifier, a syntax error is raised at compile-time

## Code example
```c
int a[10], b, i;

b = 24;
i = 0;

// a array initilization
while(i < 10) {
  a[i] = i + 1;
  i = i + 1;
}

i = 0;

replace(a, b-17, 5); // a = {1, 2, 3, 4, 5, 6, 5, 8, 9, 10}

while(i < 10) {
  write(a[i]);
  i = i + 1;
}

i = 0;

replace(a, 5, b/2); // a = {1, 2, 3, 4, 12, 6, 12, 8, 9, 10}

while(i < 10) {
  write(a[i]);
  i = i + 1;
}

i = 0;

replace(a, (-b)*10, -24+b); // a = {1, 2, 3, 4, 5, 6, 5, 8, 9, 10}

while(i < 10) {
  write(a[i]);
  i = i + 1;
}

i = 0;
```

***

1) _replace_ replaces all items in `a` whose value is `b-17=7` with `5`. Only item at index 6 is equal to 7, therefore its valueis replaced with 5.

2) _replace_ replaces all items whose value is `5` with `b/2=12`. Items at index 4 and 6 satisfy the condition and are indeed replaced with the value 12.

3) _replace_ finds all items of value `-b x 10 = -120` and replaces them with `-24 + b = 0`. Since there are no items in the array with the specified value. the array stays unchanged.

## Resolution
**scanner.l**

I need to include the **replace** statement new token: in particular the REPLACE token, so that it can be recognized.

```c
"replace"                 { return REPLACE; }
```

whenever in a program the scanner sees **replace**, it returns REPLACE.


***


**parser.y**

In the parser file there will be the majority of the work.

1. token declaration

```c
%token REPLACE
```


2. Insert the replace statement in the **list of statements** available.

```c
statement
  : assign_statement SEMI
  | if_statement
  | while_statement
  | do_while_statement SEMI
  | return_statement SEMI
  | read_statement SEMI
  | write_statement SEMI

  | replace_statement SEMI

  | SEMI
;
```

3. Since the replace is a statement we need to inserted it from scratch.

```c
replace_statement
  : REPLACE LPAR var_id COMMA exp COMMA exp RPAR
  {
    //if not an array -> error
    if(!isArray($3)){
      yyerror("First argument must be an array");
      YYERROR;
    }

    // labels creation:
    // - check procedure
    t_label *checkArrayValue = createLabel(program);
    // - replace procedure
    t_label *replaceProcedure = createLabel(program);
    // - end of replace statement
    t_label *replaceEnd = createLabel(program);
    // - return point from replace procedure
    t_label *returnFromReplace = createLabel(program);    

    // index initialization to zero
    t_regID index = getNewRegister(program);
    genADDI(program, index, REG_0, 0);
   
    // array size
    t_regID arraySize = getNewRegister(program);
    genLI(program, arraySize, $3->arraySize);


    // CHECK ARRAY ELEMENT
    assignLabel(program, checkArrayValue);
    // if the index is ge (>=) than the array size -> STOP (= go to the end)
    genBGE(program, index, arraySize, replaceEnd);
    // load a value
    t_regID arrayValue = genLoadArrayElement(program, $3, index);
    // if the array value is equal to the first exp, the replace procedure must be performed
    genBEQ(program, arrayValue, $5, replaceProcedure);
    // return from replace procedure
    assignLabel(program, returnFromReplace);
    // counter update
    genADDI(program, index, index, 1);
    // next check
    genJ(program, checkArrayValue);
    

    // REPLACE PROCEDURE
    assignLabel(program, replaceProcedure);
    // replace the array element value at position <index> with exp2 (= $7)
    genStoreRegisterToArrayElement(program, $3, index, $7);
    // go back to check array element
    genJ(program, returnFromReplace);


    // END
    assignLabel(program, replaceEnd);
  }
;
```

## Visual Representation

![230608-Visual](https://github.com/user-attachments/assets/cec61bbc-29d5-4529-92f4-28548f157674)

## Testing

1) run the command `make all` in order to let the compiler be aware about the new features/modifications

2) added the [tests/replace/replace.c](#code-example) file

3) run the command `./bin/acse ./tests/replace/replace.c -o ./tests/replace/replace.asm` to translate c code into assembly

4) run the command `./bin/asrv32im ./tests/replace/replace.asm -o ./tests/replace/replace.o` to translate assembly file into an object one

5) run the command `./bin/simrv32im ./tests/replace/replace.o` to run the object file

6) see the results

![Screenshot from 2025-04-02 16-16-47](https://github.com/user-attachments/assets/e59ea611-87bb-467a-a51c-8cf88ce42329)

## NB

* there's no explicit method that gives the possibility to store a value of a register into an other one, so that's why when we need to store in the result register ($$) the value contained in, for instance, register 5 ($5), we perform an ADDI/ADD operation in which one addend is 0/REG_0 and the second one $5.

> `$$ = $5 + REG_0 (or 0)`

* here's an image to show how the register naming works:

![230608-RegNum](https://github.com/user-attachments/assets/591ac9b0-b7b3-4869-9819-265d73c80b69)

* labels require first the **creation**

> `LABELNAME = createLabel(program)`

 then the **assignment**

> `assignLabel(program, LABELNAME)`

* scalar/array variable **DECLARATION** works in the following way:

![immagine](https://github.com/user-attachments/assets/cc37a867-aaac-4959-bf74-4c1ea86b9e13)

so that it is of type **t_symbol**.

whenever in the program there's a _var_id_, we retrieve a pointer to a **t_symbol** element

![immagine](https://github.com/user-attachments/assets/9f0cca19-38b7-4213-84d6-21762df82156)

... as in this situation ...

![image](https://github.com/user-attachments/assets/91eb3f3d-61e7-4c29-b45e-558616e37650)

 ... so that $3 (IDENTIFIER of a scalar/array variable) will be of type **t_symbol*** (pointer to t_symbol element) which has the following struct:

![immagine](https://github.com/user-attachments/assets/25fec4f9-2ea3-48e8-91f1-ad20358554d5)

because of this, I can use the `isArray()` function, which is characterized by this syntax:

![immagine](https://github.com/user-attachments/assets/e2a75ba8-41d1-49ec-8bc7-60c244850f4f)

![image](https://github.com/user-attachments/assets/a7e61627-0828-4516-9b9c-108921574f29)

Moreover, I can access to all the t_symbol fields through the dereference operator (->)

![immagine](https://github.com/user-attachments/assets/d4d9092d-1782-4edd-a6a1-c241896326b2)

* when we're dealing with arrays, always refer to the following functions:

> * ARRAY (reference + index) -> REGISTER

> ![immagine](https://github.com/user-attachments/assets/77c8d7ca-f528-4d15-a5ab-00929c84d15d)

> * REGISTER/CONSTANT -> ARRAY (reference + index)

> ![immagine](https://github.com/user-attachments/assets/443c8ba9-8cb5-41fa-9f84-b5bd571d97e2)

these enable the data motion between arrays and registers.