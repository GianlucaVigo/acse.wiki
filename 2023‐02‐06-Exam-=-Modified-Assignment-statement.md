## New feature
This [exam](https://github.com/GianlucaVigo/acse/tree/23-02-06) is requesting the definition of the **modified assignment statement**

## How does the feature work?
In the unmodified _Lance_ language, assignments can only specify one variable on the left side of the '=' token, and one expression on the right-hand side of the '=' token.
In addition to this syntax, comma-separated lists of variables and comma-separated lists of expressions shall be allowed to appear on the left and right sides of the '=' token respectively.

NB:
* The length os the two lists must be the same, otherwise SYNTAX ERROR.
* The list on the left-hand side should NOT include array elements, otherwise SYNTAX ERROR.
* The order of variables in the list matches the order of expressions: the first expression is assigned to the first first variable and so on.
* The order in which the assignments are made in the compiled code is unspecified.

## Code example

Correct execution

```c
int d, a, b, c, e, f, g;
d = 34;
a, b, c = 10, 23, 41;
e, f, g = a*2, 16/4, b*c;

// Simple assignment
write(d); // 34

// Multiple assignment
write(a); // 10
write(b); // 23
write(c); // 41

// Multiple assignment (complex case)
write(e); // 20
write(f); // 4
write(g); // 943
```
---

Execution with errors:

```c
// More vars than exprs
int a, b, c;

a, b, c = 10, 13;


// More exprs than vars
/*
int a, b, c;
c = 10;
a, b = 12, 13, 14;
*/


// Array case
/*
int a[2], b;

a[1] = 4;
b, a[0] = 1, 2;

write(a[0]);
write(a[1]);
write(b);
*/
```

where:

1) MORE VARS THAN EXPRS case -> syntax error!

2) MORE EXPRS THAN VARS case -> syntax error!

3) ARRAY case -> syntax error!



## Resolution
**scanner.l**

In the _scanner.l_ file, I don't need to add new tokens since the '= (ASSIGN)' is already defined.



***


**parser.y**

In the parser file there will be the majority of the work.

1. defined a global variable to hold the variable list

```c
// multiple assignment lists
t_listNode *varListNode = NULL;
```


2. Expand the scalar assignment only (the array one has been left unchanged)

```c
/* An assignment statement stores the value of an expression in the memory
 * location of a given scalar variable or array element. */
assign_statement
  : var_list ASSIGN exp_list // SCALAR assignment (modified)
  {
    printf("\n-----------------------------------------------------\n");

    if(listLength(varListNode) > 0){
      yyerror("Number of variables is greater than the number of provided expressions");
      YYERROR;
    }
  }
  | var_id LSQUARE exp RSQUARE ASSIGN exp // ARRAY assignment (unchanged)
  {
    genStoreRegisterToArrayElement(program, $1, $3, $6);
  }
;

exp_list
  : exp_list COMMA single_exp
  | single_exp
;

single_exp
  : exp {
    printf("\nexp START\n");

    if(listLength(varListNode) == 0){ // varListNode is empty = zero length list
      yyerror("Number of expressions is greater than the number of variables provided");
      YYERROR;
    }

    printf("\tvar list lenght BEFORE: ");
    printf("%d\n", listLength(varListNode));

    printf("\t\tCurrent head is: ");
    printf("%s\n", ((t_symbol *)varListNode->data)->ID);

    t_symbol *var_to_assign = ((t_symbol *)varListNode->data);

    genStoreRegisterToVariable(program, var_to_assign, $1);

    printf("\t\t\t..Assignment completed..\n");

    varListNode = listRemoveNode(varListNode, varListNode);
    printf("\t\tHead var removed\n");

    printf("\tvar list lenght AFTER: ");
    printf("%d\n", listLength(varListNode));

    printf("exp END\n");
  }
;

var_list
  : var_list COMMA single_var
  | single_var
;

single_var
  : var_id {

    // if an array -> error
    if (isArray($1)){
      yyerror("Can't have an array on the left hand part of a multiple assignment");
      YYERROR;
    }

    varListNode = listInsert(varListNode, $1, -1);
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