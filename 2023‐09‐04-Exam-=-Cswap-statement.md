## New feature
This [exam](https://github.com/GianlucaVigo/acse/tree/23-09-04) is requesting the definition of the **cswap statement**

## How does the feature work?
The **cswap** statement has the following syntax:

> **cswap** (_var1_, _exp1_, _exp2_, _var2_);

The execution of the **cswap** statement implies the following actions:

```
checking if var1 == exp1:
  * TRUE, var1 = exp2 and var2 = var1 (its old value)
  * FALSE, var1 unmodified and var2 = var1
```

**NB**:
Notice that, we can rewrite the checking in the following way:

```
var2 = var1
checking if var1 == exp1:
  * TRUE, var1 = exp2
  * FALSE, var1 unmodified (do nothing)
```

## Code example
```c
int  a, b;

a = 10;

cswap(a, 10, 11, b); // compare successful

// a == 11, b == 10
write(a);
write(b);

cswap(a, 12, 15*2, b); // compare failed

// a == 11, b == 11
write(a);
write(b);
```

***

* The first **cswap** statement checks variable `a` and the expression `10` which are indeed equal so that the comparison is successful:
  * `var1 = exp2 -> a = 11`
  * `var2 = (old) var1 -> b = 10`


* The second **cswap** statement checks variable `a` and the expression `12` which are different so that the comparison fails:
  * `var1 unmodified -> a = 11`
  * `var2 = var1 -> b = 11`


## Resolution
**scanner.l**

I need to include the **cswap** statement new token: in particular the CSWAP token, so that it can be recognized.

```c
"cswap"              { return CSWAP; }
```

whenever in a program the scanner sees **cswap**, it will return CSWAP.

***

**parser.y**

In the parser file there will be the majority of the work.

1. token declaration

I declare the CSWAP token in the specific section:

```C
%token EOF_TOK  // End of file.
%token LPAR RPAR LSQUARE RSQUARE LBRACE RBRACE
%token COMMA SEMI PLUS MINUS MUL_OP DIV_OP MOD_OP
%token AND_OP XOR_OP OR_OP NOT_OP
%token ASSIGN LT GT SHL_OP SHR_OP EQ NOTEQ LTEQ GTEQ
%token ANDAND OROR
%token TYPE
%token RETURN
%token READ WRITE ELSE

%token CSWAP
```

2. Insert the CSWAP statement in the **list of statements** available.

```C
statement
  : assign_statement SEMI
  | if_statement
  | while_statement
  | do_while_statement SEMI
  | return_statement SEMI
  | read_statement SEMI
  | write_statement SEMI

  | cswap_statement SEMI

  | SEMI
;
```

3. Since the **cswap_statement** is indeed a statement, we need to inserted it from scratch.

```c
// 04-09-2023: cswap statement
cswap_statement
  : CSWAP LPAR var_id COMMA exp COMMA exp COMMA var_id RPAR
  {
    // label associated to the END of the program
    t_label *lEnd = createLabel(program);

    // reading vars & storing their values in registers
    t_regID var1 = genLoadVariable(program, $3);
    t_regID var2 = genLoadVariable(program, $9);

    // in both cases: var2 = var1
    genStoreRegisterToVariable(program, $9, var1);
    
    // if var1 != exp1 -> FALSE case (needed operations already performed)
    genBNE(program, var1, $5, lEnd);

    // var1 = exp2
    genStoreRegisterToVariable(program, $3, $7);
    
    // here the program ends
    assignLabel(program, lEnd);
  }
;
```

## Visual Representation

![230904-Visual](https://github.com/user-attachments/assets/18388c1b-e2b6-406f-8030-0da92e4d78dd)

## Testing

1) run the command `make all` in order to let the compiler be aware about the new features/modifications

2) added the [tests/cswap/cswap.c](#code-example) file

3) run the command `./bin/acse ./tests/cswap/cswap.c -o ./tests/cswap/cswap.asm` to translate c code into assembly

4) run the command `./bin/asrv32im ./tests/cswap/cswap.asm -o ./tests/cswap/cswap.o` to translate assembly file into an object one

5) run the command `./bin/simrv32im ./tests/cswap/cswap.o` to run the object file

6) see the results

![230904_Result](https://github.com/user-attachments/assets/fc865829-0d8b-41ec-bd25-e822f23e73e9)

## NB

* there's no explicit method that gives the possibility to store a value of a register into an other one, so that's why when we need to store in the result register ($$) the value contained in, for instance, register 5 ($5), we perform an ADDI/ADD operation in which one addend is 0/REG_0 and the second one $5.

> `$$ = $5 + REG_0 (or 0)`

* here's an image to show how the register naming works:

![230904-RegNum](https://github.com/user-attachments/assets/b49a116a-a1c8-4215-95c6-91e4b684b1bf)

* labels require first the **creation**

> `LABELNAME = createLabel(program)`

 then the **assignment**

> `assignLabel(program, LABELNAME)`