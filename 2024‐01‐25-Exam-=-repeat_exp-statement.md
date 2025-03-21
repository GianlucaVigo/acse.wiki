## New feature
This [exam](https://github.com/GianlucaVigo/acse/tree/24-01-25) is requesting the definition of the **repeat_exp statement**

## How does the feature work?
The **repeat_exp** statement has the following syntax:

> **repeat_exp** (_var_ = _exp1_, _exp2_, _exp3_);

The **repeat_exp** statement implements a simple loop which, at **every iteration**, re-computes _exp3_ and assigns it to _var_.

_var_ is initialized to the value of _exp1_ **before the loop**.

The number of iterations is controlled by _exp2_.


NB:
* if _exp2_ is **zero or negative**, the loop should never iterate, leaving _var_ to its initial value (= _exp1_)
* assume that _exp2_ does not use _var_ in its definition -> _exp2_ **does not change** during the execution of the loop

## Code example
```c
int  a, b;

repeat_exp(a=0, 10, a+1); // a == 10

write(a);

repeat_exp(b=a*3, a-15, b-1); // b == 30

write(b);

repeat_exp(a=1000, 3, (a+4096576/a)/2); // a == 2024

write(a);
```

***

* The first **repeat_exp** statement initializes `a = 0`, the performs the assignment 
`a <- a+1`
ten times (as specified by _exp2_) leaving 
`a = 10`
at the end.

* The second **repeat_exp** statement initializes `b = a * 3 // b = 30`, but then _exp2_ evaluates to `-5` (**negative value case**). So that b is left to 30.

* The third **repeat_exp** statement is another case (slightly more horrible) to consider.

## Resolution
**scanner.l**

I need to include the **repeat_exp** statement new token: in particular the REPEAT_EXP token, so that it can be recognized.

```c
"repeat_exp"              { return REPEAT_EXP; }
```

whenever in a program the scanner sees **repeat_exp**, it will return REPEAT_EXP.

***

**parser.h**

TO CONTINUE

I need to associate to the IF_REPEAT token a semantic value. 

This means that I'm associating to the IF_REPEAT token two informations:
* exit label
* loop label
that will always be necessary whenever a if-repeat-until statement is inserted in the code.

`typedef struct {`

`  t_label *exit;`

`  t_label *loop;`

`} t_ifRepeatStmt;`

***

**parser.y**

In the parser file there will be the majority of the work.

1. union declaration

`%union {`

`  int integer;`

`  char *string;`

`  t_regID reg;`

`  t_symbol *var;`

`  t_listNode *list;`

`  t_label *label;`

`  t_ifStmt ifStmt;`

`  t_whileStmt whileStmt;`

**`  t_ifRepeatStmt ifRepeatStmt;`**

`}`

through this declaration we can use "ifRepeatStmt" as an alternative of "t_ifRepeatStmt" in the code.

2. token declaration

`%token UNTIL`

since the IF_REPEAT token has a semantic value, I specify it in an other section:

`%token <ifStmt> IF`

`%token <whileStmt> WHILE`

`%token <label> DO`

`%token <string> IDENTIFIER`

`%token <integer> NUMBER`

**`%token <ifRepeatStmt> IF_REPEAT`**

3. Insert the if-repeat-until statement in the **list of statements** available.

`statement`

`  : assign_statement SEMI`

`  | if_statement`

`  | while_statement`

`  | do_while_statement SEMI`

`  | return_statement SEMI`

`  | read_statement SEMI`

`  | write_statement SEMI`

**`  | if_repeat_statement SEMI`**

`  | SEMI`

`;`

4. Since the if-repeat-until is a statement we need to inserted it from scratch.

`if_repeat_statement`

`  : IF_REPEAT LPAR exp RPAR { `

// creation of the two labels

// - one for the end of the program

`    $1.exit = createLabel(program);`

// - one for indicating the starting point of the loop

`    $1.loop = createLabel(program);`
    
// if exp1 (stored in ) is FALSE (= 0) the loop is NOT executed so -jump-> to end of the program

// if exp1 is TRUE -> execute loops (go to next instruction)

`    genBEQ(program, $3, REG_0, $1.exit);`
    
// starting point of each loop

`    assignLabel(program, $1.loop);`

`  } code_block UNTIL LPAR exp RPAR {`
    
// executes the loop while exp2 is FALSE -jump-> loop label, when expr2 is TRUE the loop stops

`    genBEQ(program, $9, REG_0, .loop);`
    
// end of the statement

`    assignLabel(program, $1.exit);`

`  }`

`;`

## Visual Representation

![240613 Visual Rep](https://github.com/user-attachments/assets/9c1602e3-9bdf-4656-a724-890f61e8c9cc)

## Testing

1) run the command `make all` in order to let the compiler be aware about the new features/modifications

2) added the [tests/if-rep-until/if-rep.c](#code-example) file

3) run the command `./bin/acse ./tests/if-rep-until/if-rep.c -o ./tests/if-rep-until/if-rep.asm` to translate c code into assembly

4) run the command `./bin/asrv32im ./tests/if-rep-until/if-rep.asm -o ./tests/if-rep-until/if-rep.o` to translate assembly file into an object one

5) run the command `./bin/simrv32im ./tests/if-rep-until/if-rep.o` to run the object file

6) see the results

input: 2

![240613_Result 2](https://github.com/user-attachments/assets/78d4a7de-33d9-4f68-9f10-21403fcd7439)

input: 5

![240613_Result 5](https://github.com/user-attachments/assets/9f9cd2a0-5189-44ce-9ed2-b9deeea6a68f)

## NB

* there's no explicit method that gives the possibility to store a value of a register into an other one, so that's why when we need to store in the result register ($$) the value contained in, for instance, register 5 ($5), we perform an ADDI/ADD operation in which one addend is 0/REG_0 and the second one $5.

> `$$ = $5 + REG_0 (or 0)`

* here's an image to show how the register naming works:

![240613 RegNums](https://github.com/user-attachments/assets/2d015ed1-d923-4743-9cab-955286d6facc)

* labels require first the **creation**

> `LABELNAME = createLabel(program)`

 then the **assignment**

> `assignLabel(program, LABELNAME)`