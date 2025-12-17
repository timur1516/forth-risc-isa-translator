# Forth. Translator and Model

---

![Forth](https://img.shields.io/badge/Forth-language-blue)
![RISC](https://img.shields.io/badge/RISC-ISA-orange)
![Harvard](https://img.shields.io/badge/Harvard-architecture-green)
![Python](https://img.shields.io/badge/Python-3.12+-yellow)
![Pytest](https://img.shields.io/badge/pytest-golden_tests-brightgreen)

>A Forth-like language translator + a RISC/Harvard CPU model with interrupts, memory-mapped I/O, and golden tests.

## Programming language

### Syntax

Extended Backus–Naur Form:

```ebnf
program ::= term EOF

term ::= word
       | statement
       | term term

word ::= symbol
       | number
       | extended-number
       | operation

statement ::= definition-statement
            | declaration-statement
            | interrupt-statement

symbol ::= defined-word
         | variable-name

number ::= [-2^31; 2^31-1]

extended-number ::= [-2^63; 2^63-1]'.'

operation ::= arithmetic-operation
            | extended-arithmetic-operation
            | binary-operation
            | logical-operation
            | stack-operation
            | extended-stack-operation
            | memory-operation
            | extended-memory-operation
            | io-operation
            | interrupt-operation

definition-statement ::= ':' defined-word statement-body ';'

declaration-statement ::= variable-declaration
                       |  extended-variable-declaration
                       |  string-literal-declaration
                       |  memory-block-declaration

interrupt-statement ::= 'begin_int' block 'end_int'

arithmetic-operation ::= '+' | '-' | '*' | '/'

extended-arithmetic-operation ::= '2+' | '2-' | '2*'

binary-operation ::= 'and' | 'or' | 'not' | 'xor'

logical-operation ::= '=' | '!=' | '>' | '>=' | '<' | '<='

stack-operation ::= 'dup' | 'drop' | 'swap' | 'over'

extended-stack-operation ::= '2dup' | '2drop' | '2swap' | '2over'

memory-operation ::= 'store' | 'load'

extended-memory-operation ::= '2store' | '2load'

io-operation ::= 'print' | 'read'

interrupt-operation ::= 'en_int' | 'di_int'

statement-body ::= block
                |  if-statement
                |  loop-statement
                |  statement-body

variable-declaration ::= 'var' variable-name

extended-variable-declaration ::= '2var' variable-name

string-literal-declaration ::= 'str' variable-name literal

memory-block-declaration ::= 'alloc' variable-name memory-block-size

block ::= word
        | block block

if-statement ::= 'if' statement-body ('then' | ('else' statement-body 'then'))

loop-statement ::= 'begin' statement-body 'until'

literal ::= '"' ascii-symbol'"'

memory-block-size ::= [1; 2^31 - 1]
```

### Semantics

* `<number>` -- push the value `number` onto the top of the stack
* `<extended-number>.` -- push the double-precision value `extended-number` onto the stack (the most significant part is
  on top of the stack)
* `+` -- add the two top elements of the stack and push the result onto the stack. Operands are removed from the stack
* `-` -- subtract the first value on the stack from the second one and push the result onto the stack. Operands are
  removed from the stack
* `*` -- multiply the two top elements of the stack and push the result onto the stack. Operands are removed from the
  stack
* `/` -- integer-divide the second stack element by the first one and push the result onto the stack. Operands are
  removed from the stack
* `2+` -- add two double-precision numbers and push the result onto the stack. Operands are removed from the stack
* `2-` -- subtract the top double-precision number from the one below it and push the result onto the stack. Operands
  are removed from the stack
* `2*` -- multiply the two top stack elements and push the result as a double-precision number onto the stack. Operands
  are removed from the stack
* `and` -- perform bitwise `AND` on the two top stack elements and push the result onto the stack. Operands are removed
  from the stack
* `or` -- perform bitwise `OR` on the two top stack elements and push the result onto the stack. Operands are removed
  from the stack
* `not` -- perform bitwise `NOT` on the top stack element
* `xor` -- perform bitwise `XOR` on the two top stack elements and push the result onto the stack. Operands are removed
  from the stack
* `=` -- compare the first and second stack elements for equality and push the result onto the stack. Operands are
  removed from the stack
* `!=` -- compare the first and second stack elements for inequality and push the result onto the stack. Operands are
  removed from the stack
* `>` -- check that the second stack element is strictly greater than the first one and push the result onto the stack.
  Operands are removed from the stack
* `<` -- check that the second stack element is strictly less than the first one and push the result onto the stack.
  Operands are removed from the stack
* `>=` -- check that the second stack element is greater than or equal to the first one and push the result onto the
  stack. Operands are removed from the stack
* `<=` -- check that the second stack element is less than or equal to the first one and push the result onto the
  stack. Operands are removed from the stack
* `dup` -- duplicate the top stack element
* `drop` -- remove the top stack element
* `swap` -- swap the top stack element with the one below it
* `over` -- push onto the stack the element one below the current top
* `2dup` -- like `dup`, but for a double-precision number
* `2drop` -- like `drop`, but for a double-precision number
* `2swap` -- like `swap`, but for a double-precision number
* `2over` -- like `over`, but for a double-precision number
* `store` -- take the top stack element and store it at the address contained in the second stack element. Both the value
  and the address are removed from the stack
* `load` -- take the address from the first stack element and push the value stored at that address onto the stack. The
  address is removed from the stack
* `2store` -- like `store`, but for a double-precision number. The most significant part is written first, then the least
  significant part
* `2load` -- like `load`, but for a double-precision number. The most significant part will be on top of the stack
* `print` -- take the top stack element and output it to the standard output stream
* `read` -- read a value from the standard input stream and push it onto the stack
* `begin_int <block> end_int` -- define an interrupt handler
* `if <block> then` -- if the top stack element is true, execute the instructions from `block`. The checked element is
  removed from the stack
* `if <block1> else <block2> then` -- if the top stack element is true, execute `block1`, otherwise execute `block2`. The
  checked element is removed from the stack
* `begin <block> until` -- if after executing the instructions from `block` the top stack element is true, then the block
  is executed again. The checked element is removed from the stack
* `var <name>` -- declare a variable named `name`. The variable is bound to a specific memory cell
* `2var <name>` -- declare a double-precision variable named `name`. Two memory cells are allocated, and the variable is
  bound to the address of the first one. The number is stored as most- and least-significant parts. The most significant
  part is placed in memory before the least significant part
* `str <name> " <literal>"` -- declare a string literal named `name`. The literal is stored in memory as a Pascal string.
  The variable is bound to the start address of the string (effectively the cell that stores the string length)
* `alloc <name> <size>` -- allocate a memory block of size `size` named `name`. The size is specified in memory cells.
  The variable is bound to the start address of the block
* `: <name> <body> ;` -- create a definition named `name` with body `body`
* `<definition-name>` -- at compile time this value is replaced by the block corresponding to the specified definition
* `<variable-name>` -- push onto the stack the address of the variable named `variable-name`
* `en_int` -- enable interrupts
* `di_int` -- disable interrupts

### Comments

Start with `\` and continue until the end of the line.

### Including code from other files

* Implemented using the `#include "path_to_file"` construct
* Performs a textual substitution of the entire contents of the specified file instead of the line with `#inlude`
* Basic support for repeated includes is implemented by storing paths of already included files in a `set`

### Implementation details

* Loops and conditions can only appear inside definitions (`definition`)
* Arbitrary nesting depth of loops and conditions is supported
* In situations where truthiness is checked, `false` is the zero value, and any other value is considered `true`
* All definitions (`definition`) are replaced by their content at translation time
* All interrupt handlers are merged into a single one
* When storing string literals, they are placed one character per memory cell, without tight packing

### Execution order

The program executes sequentially, one instruction after another.

### Memory

* Allocated statically at translation time
* Shared for the entire program
* String literals and data blocks are stored in memory in Pascal-string format
* Memory for variables and data blocks is allocated statically and initialized to zero
* The stack is part of memory and grows downward from higher addresses to lower ones

### Scopes

All data lives in a single global scope.

### Typing, literal kinds

The language defines four kinds of literals:

* String
* Integer
* Double-precision integer
* Data blocks

There is no typing, because user-defined variables are pointers to a memory cell and are not bound to a type.

## Memory organization

* Harvard architecture

* Machine word size:

  * Instruction memory: 32 bits
  * Data memory: 32 bits

* Linear address space

* Data memory stores string literals, variables, and data blocks

* Instruction memory stores instructions to execute

* Interaction with data memory happens via `load` and `store`

* Addressing modes:

  * Direct absolute
  * Relative

* The minimal data unit is a machine word (4 bytes), so addressing is performed in machine words

> The decision to use machine-word addressing was motivated by the following properties of this model:
>
> * Strings are not stored densely in memory
> * The minimal data unit that the forth language can work with is the machine word
> * External devices output one machine word at a time

* Data is stored in memory in Big-endian format
* String literals are stored in memory in Pascal-string format, one character per memory cell (without tight packing)
* Integer literals are loaded directly if their value fits into the 21-bit immediate argument. Otherwise loading happens in
  two stages using `lui`
* Double-precision integer literals are stored in two cells and loaded as two integer literals. When placed on the stack
  and in memory, the most significant word is placed before the least significant word
* Data blocks are stored in memory as a contiguous sequence of cells in Pascal representation: first the length, then the
  data
* All variables are mapped to memory at translation time
* At the start of data memory, space is reserved for input/output cells

```plaintext
          Data memory
+------------------------------+
| 00  : input cell             |
| 01  : output cell            |
| 02  : str literals           |
| 03  : str literals           |
|    ...                       |
| k+0 : variable 1             |
| k+1 : variable 2             |
|    ...                       |
| n-2 : stack                  |
| n-1 : stack                  |
+------------------------------+
```

### Registers

The model includes the following general-purpose registers:

* `SP` -- stack pointer
* `T0` -- temporary register
* `T1` -- temporary register
* `T2` -- temporary register
* `T3` -- temporary register
* `ZERO` -- machine zero

Instruction memory addressing uses register `PC`.

For interrupts, the model also includes the following registers:

* `PC_BUF` -- register to save `PC` when jumping to the interrupt handler subroutine
* `INT_RQ` -- register holding the interrupt request flag. Set by the input device. Can be cleared by a special signal
* `INT_ADDR` -- register holding the interrupt handler subroutine address (set before running the model)
* `INT_EN` -- register holding the flag that determines whether interrupts are enabled (cleared by default). Can be set or
  cleared by special signals
* `STATE` -- register holding the CPU state. Changes cyclically by a special signal

> The decision to use a single register for the interrupt handler address instead of interrupt vectors was made because
> the assignment does not предполагает more than one external device.

To save the general-purpose register state on an interrupt, the model uses a
`shadow register file`, which contains all general-purpose registers except `ZERO`

> The decision to use a `shadow register file` instead of the standard RISC approach of saving registers to the stack was
> made because the forth language is entirely stack-based, so filling it with any data other than what the program
> expects is not rational.
>
> An alternative with two stacks was not implemented due to unnecessary complexity in memory organization.

## Instruction set

### CPU features

* Memory access is performed using `load` and `store`
* I/O device: `memory-mapped`; input and output are mapped to addresses $0$ and $1$ in data memory respectively
* Input is interrupt-driven
* Interrupt handler address is set in `INT_ADDR` before running the model
* Interrupts can be enabled/disabled by setting the flag in `INT_EN`
* Interrupts are disabled by default
* Before jumping to the interrupt handler, general-purpose registers are saved into the `shadow register file`
* Since `forth` is stack-based, interrupt handlers must not change the stack state. If they do, behavior is undefined,
  because the stack pointer will be restored to the state before the interrupt began

### Instruction set

| Name   | Syntax                  | Cycles | Mnemonic                                                                                   | Description                                                                    |
| :----- | ----------------------- | :----: | :----------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------- |
| `lui`  | `lui <rd> <k>`          |    1   | `rd <- k << 8`                                                                             | Loads the immediate value `k` shifted left by 8 bits into register `rd`        |
| `j`    | `j <k>`                 |    1   | `pc <- pc + k`                                                                             | Jumps by offset `k` relative to `PC`                                           |
| `sw`   | `sw <rs1> <rs2> <k>`    |    2   | `M[rs1 + k] <- rs2`                                                                        | Stores value from register `rs2` into memory at address in `rs1`               |
| `lw`   | `lw <rs1> <rd> <k>`     |    2   | `rd <- M[rs1 + k]`                                                                         | Loads value from memory at address in `rs1` into register `rd`                 |
| `addi` | `addi <rs1> <rd> <k>`   |    1   | `rd <- rs1 + k`                                                                            | Adds immediate `k` to `rs1` and writes the result to `rd`                      |
| `jr`   | `jr <rs1> <k>`          |    1   | `rd <- pc + 1; pc <- rs1 + k`                                                              | Jumps by offset `k` relative to `rs1`, saving next instruction address in `rd` |
| `beq`  | `beq <rs1> <rs2> <k>`   |    2   | `zero <- rs1 - rs2; IF zero_flag THEN pc <- pc + k`                                        | Jumps by offset `k` relative to `PC` if `rs1 == rs2`                           |
| `bne`  | `bne <rs1> <rs2> <k>`   |    2   | `zero <- rs1 - rs2; IF NOT zero_flag THEN pc <- pc + k`                                    | Jumps by offset `k` relative to `PC` if `rs1 != rs2`                           |
| `bgt`  | `bgt <rs1> <rs2> <k>`   |    2   | `zero <- rs1 - rs2; IF NOT zero_flag AND negative_flag == overflow_flag THEN pc <- pc + k` | Jumps by offset `k` relative to `PC` if `rs1 > rs2`                            |
| `blt`  | `blt <rs1> <rs2> <k>`   |    2   | `zero <- rs1 - rs2; IF NOT zero_flag AND negative_flag != overflow_flag THEN pc <- pc + k` | Jumps by offset `k` relative to `PC` if `rs1 < rs2`                            |
| `add`  | `add <rs1> <rs2> <rd>`  |    1   | `rd <- rs1 + rs2`                                                                          | Adds `rs1` and `rs2` and stores the result in `rd`                             |
| `addс` | `addс <rs1> <rs2> <rd>` |    1   | `rd <- ((rs1 + rs2) >> WORD_SIZE) & 1`                                                     | Adds `rs1` and `rs2` and stores the carry flag into `rd`                       |
| `sub`  | `sub <rs1> <rs2> <rd>`  |    1   | `rd <- rs1 - rs2`                                                                          | Subtracts `rs2` from `rs1` and stores the result in `rd`                       |
| `mul`  | `mul <rs1> <rs2> <rd>`  |    1   | `rd <- rs1 * rs2`                                                                          | Multiplies `rs1` by `rs2` and stores the result in `rd`                        |
| `mulh` | `mulh <rs1> <rs2> <rd>` |    1   | `rd <- (rs1 * rs2) >> WORD_SIZE`                                                           | Multiplies `rs1` by `rs2` and stores the high part of the result in `rd`       |
| `div`  | `div <rs1> <rs2> <rd>`  |    1   | `rd <- rs1 // rs2`                                                                         | Integer-divides `rs1` by `rs2` and stores the result in `rd`                   |
| `rem`  | `rem <rs1> <rs2> <rd>`  |    1   | `rd <- rs1 % rs2`                                                                          | Computes `rs1 % rs2` and stores the result in `rd`                             |
| `sll`  | `sll <rs1> <rs2> <rd>`  |    1   | `rd <- rs1 << rs2`                                                                         | Logical shift left of `rs1` by `rs2` bits and stores the result in `rd`        |
| `srl`  | `srl <rs1> <rs2> <rd>`  |    1   | `rd <- rs1 >> rs2`                                                                         | Logical shift right of `rs1` by `rs2` bits and stores the result in `rd`       |
| `and`  | `and <rs1> <rs2> <rd>`  |    1   | `rd <- rs1 & rs2`                                                                          | Bitwise AND of `rs1` and `rs2` into `rd`                                       |
| `or`   | `or <rs1> <rs2> <rd>`   |    1   | `rd <- rs1 \| rs2`                                                                         | Bitwise OR of `rs1` and `rs2` into `rd`                                        |
| `xor`  | `xor <rs1> <rs2> <rd>`  |    1   | `rd <- rs1 ^ rs2`                                                                          | Bitwise XOR of `rs1` and `rs2` into `rd`                                       |
| `halt` | `halt`                  |    1   | `stop`                                                                                     | Stops simulation                                                               |
| `eint` | `eint`                  |    1   | `set_int_en`                                                                               | Enables interrupts                                                             |
| `dint` | `dint`                  |    1   | `rem_int_en`                                                                               | Disables interrupts                                                            |
| `rint` | `rint`                  |    1   | `register_file <- shadow_register_file; pc <- pc_buf; state <- NORMAL`                     | Returns from interrupt handler                                                 |

### Instruction encoding

All instructions have a fixed size: $32$ bits.

The lowest $5$ bits always store the opcode.

The remaining binary representation depends on instruction type.

This CPU model defines six instruction types:

1. `R` -- arithmetic/logical ops on register operands, e.g. `add`, `sub`
2. `I` -- instructions with immediate (constant) values, e.g. `addi`, `lw`
3. `B` -- conditional branches and memory writes, e.g. `beq`, `bgt`, `sw`
4. `U` -- load large immediate values into registers, e.g. `lui`
5. `J` -- unconditional jump with PC-relative offset, e.g. `j`
6. `JR` -- unconditional jump with register-relative offset, e.g. `jr`

#### Binary representation

The encoding is as follows:

```plaintext
┌─────┬───────────────────────────────┬─────────┬─────────┬────────┬────────┐
│ type│           31...14             │ 13...11 │  10...8 │  7...5 │  4..0  │
├─────┼───────────────────────────────┼─────────┼─────────┼────────┼────────┤
│  R  │                               │   rs2   │   rs1   │   rd   │ opcode │
├─────┼───────────────────────────────┴─────────┼─────────┼────────┼────────┤
│  I  │                   imm                   │   rs1   │   rd   │ opcode │
├─────┼─────────────────────────────────────────┴─────────┼────────┼────────┤
│  U  │                         imm                       │   rd   │ opcode │
├─────┼───────────────────────────────┬─────────┬─────────┼────────┼────────┤
│  B  │              imm              │   rs2   │   rs1   │   imm  │ opcode │
├─────┼───────────────────────────────┴─────────┴─────────┴────────┼────────┤
│  J  │                             imm                            │ opcode │
├─────┼─────────────────────────────────────────┬─────────┬────────┼────────┤
│ JR  │                   imm                   │   rs1   │   imm  │ opcode │
└─────┴─────────────────────────────────────────┴─────────┴────────┴────────┘
```

There are also instructions without a type, as they only affect the CPU state. These are `halt`,
`rint`, `eint`, `dint`.

Their binary representation:

```plaintext
┌──────────────────────────────────────────────────────────────────┬────────┐
│                             31...5                               │  4..0  │
├──────────────────────────────────────────────────────────────────┼────────┤
│                                                                  │ opcode │
└──────────────────────────────────────────────────────────────────┴────────┘
```

Opcodes:

* `00000` (`0x00`) -- `lui` -- load upper part of an immediate value into a register
* `00001` (`0x01`) -- `lw` -- load word from memory into a register
* `00010` (`0x02`) -- `addi` -- add immediate value to a register
* `00011` (`0x03`) -- `add` -- add values of two registers
* `00100` (`0x04`) -- `adc` -- add and store carry into a register
* `00101` (`0x05`) -- `sub` -- subtract value of one register from another
* `00110` (`0x06`) -- `mul` -- multiply values of two registers
* `00111` (`0x07`) -- `mulh` -- multiply and take the high part of the result
* `01000` (`0x08`) -- `div` -- divide values of two registers
* `01001` (`0x09`) -- `rem` -- get remainder of division of two registers
* `01010` (`0x0A`) -- `sll` -- shift register value left
* `01011` (`0x0B`) -- `srl` -- shift register value right
* `01100` (`0x0C`) -- `and` -- bitwise AND on two registers
* `01101` (`0x0D`) -- `or` -- bitwise OR on two registers
* `01110` (`0x0E`) -- `xor` -- bitwise XOR on two registers
* `01111` (`0x0F`) -- `sw` -- store a word from a register into memory
* `10000` (`0x10`) -- `beq` -- branch if two registers are equal
* `10001` (`0x11`) -- `bne` -- branch if two registers are not equal
* `10010` (`0x12`) -- `bgt` -- branch if one register is greater than another
* `10011` (`0x13`) -- `blt` -- branch if one register is less than another
* `10100` (`0x14`) -- `j` -- jump with PC-relative offset
* `10101` (`0x15`) -- `jr` -- jump with register-relative offset
* `10110` (`0x16`) -- `halt` -- stop program execution
* `10111` (`0x17`) -- `rint` -- return from interrupt
* `11000` (`0x18`) -- `eint` -- enable interrupts
* `11001` (`0x19`) -- `dint` -- disable interrupts

#### JSON representation

* Machine code is serialized as a JSON list
* One list element equals one instruction

Example:

```json
[
  {
    "address": 0,
    "opcode": "addi",
    "rd": "t0",
    "rs1": "zero",
    "imm": -10
  },
  {
    "address": 1,
    "opcode": "addi",
    "rd": "sp",
    "rs1": "sp",
    "imm": -1
  }
]
```

Where:

* `address` -- instruction address
* `opcode` -- opcode
* `rd`, `rs1`, `rs2`, `imm` -- various instruction arguments

## Translator

CLI interface: `translator.py <input_file> <target_instructions_file> <target_data_file>`

Implemented in module: [translator](./src/translator)

Translation is split into multiple stages:

### Preprocessing

* This stage expands macros, in this case only the `#include` construct
* Implemented in module [preprocessor](src/translator/preprocessor)
* The result is program text without macros; here with expanded `#include` constructs

### Lexer

* This stage converts program text into a sequence of tokens
* Implemented in module [lexer](src/translator/lexer)
* Token definitions are in module [token](src/translator/token)

### Parser

* This stage processes the token stream according to the grammar and builds an AST
* Implemented in module [parser](src/translator/parser)
* To speed up translation, the parser and lexer work in parallel; the parser sequentially processes new tokens coming from
  the lexer
* For more convenient rule specification, the
  file [grammar_start_tokens](src/translator/token/grammar_start_tokens.py) defines expected start tokens for major grammar
  elements
* The AST and helper functions are implemented in module [ast_](src/translator/ast_)
* This stage also performs:

  * expansion of user definitions
  * extraction of string literals
  * symbol table creation
* In addition to syntax correctness checks, this module checks semantic correctness, namely:

  * Variables and definitions are declared before use
  * No duplicate variable/definition names
* It also checks that numeric literals fit the allowed ranges

### Code generator

* This stage generates machine code from the AST, symbol table, and string literal list
* Implemented in module [code_generator](./src/translator/code_generator)
* This stage also performs:

  * Data block construction (saving string literals, allocating memory for variables and data blocks)
  * Interrupt handler block construction and appending it to the main program

#### Machine code generation rules

* During generation, lists of data, main program instructions, and interrupt instructions are filled
* The AST is traversed recursively using the visitor pattern implemented in
  class [ast_node_visitor](src/translator/ast_/ast_node_visitor.py)
* All generation rules that explicitly create instructions are placed in
  file [instruction_producers](src/translator/code_generator/instruction_producers.py) for convenience
* Data and instructions are stored as special objects, each holding its address alongside the core information
* Variables, string literals, and data blocks are placed sequentially in memory. As placement proceeds, the symbol table
  updates the address of each construct, which is then used for memory accesses
* Numeric literals are first converted into binary form and then loaded as:

  * direct load (`addi`) if the value fits in $[-2^{20}, 2^{20}-1]$
  * `lui` + `addi` otherwise
* Double-precision values are first split into two machine words and then each is loaded as described above
* Loops and conditions are implemented using conditional and unconditional jumps
* To correctly handle conditional and unconditional jumps, the instruction array initially contains stubs in the form of
  labels and jump placeholders, which are replaced with real instructions after addresses are known
* Once data and instruction lists are built, a `halt` instruction is appended to the end of the main program, then linking
  happens:

  * Instruction addresses are assigned sequentially; the main instruction block starts at zero; the interrupt handler
    address can be set in the constants file [constants](src/constants.py)
  * It is checked that all instructions fit into instruction memory (size also defined in constants) and that the main
    block does not overlap the interrupt block
  * Data addresses are assigned in order; the start address is set in constants (since initial addresses are reserved
    for I/O)
* After linking, jump resolution replaces placeholders with real jump instructions

> This was done because before linking it is impossible to know how far the jump must go, and this directly affects the
> number of instructions needed to implement the jump.
>
> This is due to RISC-V instruction encoding limitations: a single instruction cannot contain a full 32-bit address.
> Therefore, if a one-instruction PC-relative jump is not possible, a register-relative jump via `JR` can be used, but it
> takes more than one instruction because the address must be loaded via `lui` and `addi`, and then the jump is executed.

## CPU model

CLI interface: `machine.py <instructions_bin_file> <data_bin_file> <input_file>`.

Implemented in module: [machine](./src/machine).

### DataPath

Implemented in class [DataPath](./src/machine/data_path.py).

![data-path.svg](img/data-path.svg)

Signals are implemented as class methods. Since signals may have different effects depending on multiplexer
configuration, there may be multiple implementations of the same signal.

#### Data Path signals

* `latch_data_address` -- latch the value into the data memory address
* `store_registers` -- latch the shadow register file
* `restore_registers` -- latch the main register file
* `data_memory_store` -- write a value to memory

  * If output device address is selected, the value is appended to the output buffer
  * If input device address is selected, an exception is raised
* `data_memory_load` -- read a value from memory

  * If input device address is selected, the value is taken from the input buffer
  * If output device address is selected, an exception is raised
* `perform_alu_operation` -- perform an ALU operation and set flags. Depending on multiplexer signals, the following
  variants are possible:

  * `reg` `reg` -- both operands are registers
  * `reg` `imm` -- first operand is a register, second operand is an immediate value after sign extension
  * `reg` `uimm` -- first operand is a register, second operand is an immediate value shifted left by 8 bits
  * `pc` `imm` -- first operand is the program counter value from the Control Unit, second operand is an immediate value
    after sign extension

#### Flags

Set after each ALU operation result:

* `zero` -- result is zero
* `negative` -- result is negative
* `overflow` -- overflow occurred during the operation

### ControlUnit

Implemented in class [ControlUnit](./src/machine/control_unit.py).

![control-unit.svg](img/control-unit.svg).

* Hardwired (fully implemented in Python) 🧠
* Method `process_next_tick` models a full instruction execution cycle (1–2 CPU ticks)
* `step_counter` is needed for multi-cycle instructions

#### Interrupts

CPU states for interrupt handling:

* `NORMAL` -- normal mode: sequential fetch/execute from instruction memory
* `INT_ENTER` -- saves general-purpose registers into the `shadow register file` and jumps to the interrupt handler
* `INT_BODY` -- same as `NORMAL`, but interrupts are disabled

Interrupts are only enabled in state `NORMAL`.

The CPU state is stored in register `STATE` and can be shifted by a signal. This yields the following cycle:

```plaintext
NORMAL  -->   INT_ENTER  -->  INT_BODY  --> NORMAL  -->   ...
```

##### Interrupt handling cycle

At the beginning of each tick, the interrupt schedule is checked for the current tick number. If a match is found,
interrupts are enabled, and the CPU is in a state that allows interrupts, the interrupt request flag is set and the
incoming character is written into the `input_buffer` in `data-path`.

> Using a flag instead of an immediate state switch was introduced to solve two problems:
>
> 1. Prevent entering the interrupt cycle during a multi-cycle instruction (e.g. memory access)
> 2. Preserve the fact that an interrupt was requested even if it cannot be handled right now

If the interrupt request flag is set, the CPU state is `NORMAL`, and `step` equals zero (i.e., we are not inside a
multi-cycle instruction), the CPU switches to `INT_ENTER` and moves to the next tick.

In state `INT_ENTER`, all general-purpose registers are saved into the `shadow register file`. In the same tick, the
current `PC` is saved into `PC_BUF`. In the next tick, `INT_ADDR` is written into `PC`, and the CPU state changes to
`INT_BODY`.

In state `INT_BODY`, the CPU executes instructions sequentially just like in `NORMAL`. The only difference is that
interrupts are disabled.

To exit the interrupt handler, the special instruction `rint` is defined: it restores general-purpose registers from the
`shadow register file`, and in the same tick writes `PC_BUF` back into `PC` and sets the CPU state to `NORMAL`.

---

Signals are implemented as class methods. Since signals may have different effects depending on multiplexer
configuration, there may be multiple implementations of the same signal.

#### Control Unit signals

* `latch_pc` -- latch the program counter. Depending on multiplexer configuration, the following variants are possible:

  * `latch_pc_seq` -- latch the program counter incremented by one
  * `latch_pc_imm` -- latch the program counter shifted by immediate `imm`
  * `latch_pc_reg` -- latch the program counter shifted by `imm` relative to a register value
  * `latch_pc_buf` -- latch the program counter from the PC buffer
  * `latch_pc_interrupt` -- latch the program counter with the interrupt handler address
* `latch_pc_interrupt_buffer` -- latch the PC buffer with the current PC value
* `rem_int_rq` -- clear the interrupt request flag
* `set_int_en` -- set the interrupt enable flag
* `rem_int_en` -- clear the interrupt enable flag
* `shift_state` -- switch the CPU state

### Model runtime features

* Simulation loop is implemented in function `simulation` in file [machine.py](/src/machine/machine.py)
* One simulation step corresponds to one instruction with state output to the log
* Processor state logging uses the standard `logging` module
* The number of simulated instructions is limited
* Simulation stops when:

  * the instruction execution limit is exceeded
  * `StopIteration` is raised (when `halt` is executed)
  * accessing a non-existent memory address
  * reading from the output port or printing to the input port

## Testing

Testing is performed using golden tests ✅

Implemented in: [golden_bf_test.py](./test/golden_test.py).

Configurations:

* [golden/alg.yaml](test/golden/alg.yaml)
* [golden/cat.yaml](test/golden/cat.yaml)
* [golden/extended.yaml](test/golden/extended.yaml)
* [golden/hello.yaml](test/golden/hello.yaml)
* [golden/hello_user_name.yaml](test/golden/hello_user_name.yaml)
* [golden/sort.yaml](test/golden/sort.yaml)
* [golden/cat_int_in_int.yaml](test/golden/cat_int_in_int.yaml)

To test interrupt handling behavior, a test was added where an interrupt happens with one character, but at the moment of
actual reading the character is already different. This test is located in
[golden/cat_int_in_int.yaml](test/golden/cat_int_in_int.yaml).

Run tests: `poetry run pytest . -v`

GitHub Actions automatically on `push`

* runs golden tests (job `test`)
* checks Python formatting and runs linters (`ruff`)
* checks Markdown formatting (`markdownlint`)

GitHub Actions configuration is in files [python.yaml](.github/workflows/python.yaml)
and [markdown.yaml](.github/workflows/markdown.yaml)

Update golden tests config:  `poetry run pytest . -v --update-goldens`

For convenience, main test commands are placed into a makefile. Available targets:

* `format` -- run formatting via `try run ruff format`
* `lint` -- run linter via `try run ruff check --fix`
* `test` -- run tests via `try run pytest -v`
* `test-update-golden` -- update tests via `poetry run pytest . -v --update-goldens`
* `coverage` -- run tests and show coverage via
  `try run coverage run -m pytest . && poetry run coverage report -m`

The default target runs formatting checks, linter, and tests.

### Test results

Golden tests:

```shell
$ poetry run coverage run -m pytest . -v
============================= test session starts ==============================
platform linux -- Python 3.12.3, pytest-7.4.4, pluggy-1.5.0 -- /home/timur1516/documents/dev/ak/lab4/.venv/bin/python
cachedir: .pytest_cache
rootdir: /home/timur1516/documents/dev/ak/lab4
configfile: pyproject.toml
testpaths: test
plugins: golden-0.2.2
collected 6 items                                                              

test/golden_test.py::test_translator_and_machine[golden/hello_user_name.yaml] PASSED [ 16%]
test/golden_test.py::test_translator_and_machine[golden/hello.yaml] PASSED [ 33%]
test/golden_test.py::test_translator_and_machine[golden/cat.yaml] PASSED [ 50%]
test/golden_test.py::test_translator_and_machine[golden/extended.yaml] PASSED [ 66%]
test/golden_test.py::test_translator_and_machine[golden/alg.yaml] PASSED [ 83%]
test/golden_test.py::test_translator_and_machine[golden/sort.yaml] PASSED [100%]

============================== 6 passed in 2.01s ===============================
```

Coverage:

```shell
$ poetry run coverage report -m
Name                                                     Stmts   Miss  Cover   Missing
--------------------------------------------------------------------------------------
src/__init__.py                                              0      0   100%
src/constants.py                                            14      0   100%
src/isa/__init__.py                                          0      0   100%
src/isa/data.py                                             11      0   100%
src/isa/instructions/__init__.py                             0      0   100%
src/isa/instructions/b_instruction.py                       41      1    98%   74
src/isa/instructions/i_instruction.py                       37      1    97%   69
src/isa/instructions/instruction.py                         21      1    95%   50
src/isa/instructions/j_instruction.py                       26      1    96%   49
src/isa/instructions/jr_instruction.py                      37     18    51%   32-36, 40-42, 47-58, 62, 65
src/isa/instructions/r_instruction.py                       37      1    97%   68
src/isa/instructions/u_instruction.py                       32      1    97%   57
src/isa/memory_config.py                                     6      0   100%
src/isa/opcode_.py                                          34      0   100%
src/isa/opcode_to_instruction_map.py                        10      0   100%
src/isa/register.py                                         14      0   100%
src/isa/util/__init__.py                                     0      0   100%
src/isa/util/binary.py                                      22      1    95%   44
src/isa/util/data_translators.py                            71      2    97%   128, 134
src/machine/__init__.py                                      0      0   100%
src/machine/control_unit.py                                271     11    96%   140-141, 187, 189, 373-379
src/machine/data_path.py                                    95      3    97%   119, 141, 144
src/machine/exceptions/__init__.py                           0      0   100%
src/machine/exceptions/exceptions.py                        11      3    73%   14, 21, 28
src/machine/machine.py                                      51      5    90%   49, 97-100
src/machine/util.py                                         18      2    89%   24, 28
src/translator/__init__.py                                   0      0   100%
src/translator/ast_/__init__.py                              0      0   100%
src/translator/ast_/ast_.py                                 73      0   100%
src/translator/ast_/ast_node_visitor.py                     56     14    75%   54, 57, 60, 63, 66, 69, 72, 75, 78, 81, 84, 87, 90, 93
src/translator/ast_/ast_printer.py                          58     38    34%   30-31, 34, 37, 40, 43-44, 47-51, 54, 57, 60-69, 72-76, 79, 82, 85-89, 92, 95
src/translator/code_generator/__init__.py                    0      0   100%
src/translator/code_generator/code_generator.py            139      7    95%   91-92, 109-112, 133
src/translator/code_generator/instruction_producers.py      62      8    87%   93-101, 115-117
src/translator/code_generator/stubs.py                      37      0   100%
src/translator/exceptions/__init__.py                        0      0   100%
src/translator/exceptions/exceptions.py                     32     15    53%   21-27, 34-35, 42-43, 48-49, 54-55, 60-61
src/translator/lexer/__init__.py                             0      0   100%
src/translator/lexer/lexer.py                               82      0   100%
src/translator/parser/__init__.py                            0      0   100%
src/translator/parser/parser.py                            194     14    93%   90, 127, 148, 157, 164, 172, 180, 188, 208, 234, 245, 256, 269, 277
src/translator/preprocessor/__init__.py                      0      0   100%
src/translator/preprocessor/include_preprocessor.py         34      4    88%   51-54
src/translator/token/__init__.py                             0      0   100%
src/translator/token/grammar_start_tokens.py                19      0   100%
src/translator/token/token_.py                              11      1    91%   18
src/translator/token/token_type.py                          60      0   100%
src/translator/translator.py                                48      9    81%   69-76, 82-86
test/__init__.py                                             0      0   100%
test/golden_test.py                                         44      0   100%
--------------------------------------------------------------------------------------
TOTAL                                                     1808    161    91%
```

### Algorithms according to the variant

* [alg](examples/alg.fs)
* [cat](examples/cat.fs)
* [extended](examples/extended.fs)
* [hello](examples/hello.fs)
* [hello_user_name](examples/hello_user_name.fs)
* [sort](examples/sort.fs)

Also, for more convenient work with arrays and I/O, standard functions were implemented in files
[io](examples/stdlib/io.fs) and [buffer](examples/stdlib/buffer.fs). These files can be included into any program using
`#include`, after which their functions become available.

### Example of using the CPU model

```bash
$ ./src/machine/machine.py out/instructions.bin out/data.bin examples/hello_user_name.txt
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   0 PC:   0/0 ADDR:   0 MEM_OUT:   0 T0:   0 T1:   0 T2:   0 T3:   0 SP: 1000 	addi t0, zero, 4
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   1 PC:   1/0 ADDR:   0 MEM_OUT:   0 T0:   4 T1:   0 T2:   0 T3:   0 SP: 1000 	addi sp, sp, -1
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   2 PC:   2/0 ADDR:   0 MEM_OUT:   0 T0:   4 T1:   0 T2:   0 T3:   0 SP: 999 	sw sp, t0, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   3 PC:   2/1 ADDR: 999 MEM_OUT:   0 T0:   4 T1:   0 T2:   0 T3:   0 SP: 999 	sw sp, t0, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   4 PC:   3/0 ADDR: 999 MEM_OUT:   4 T0:   4 T1:   0 T2:   0 T3:   0 SP: 999 	lw t0, sp, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   5 PC:   3/1 ADDR: 999 MEM_OUT:   4 T0:   4 T1:   0 T2:   0 T3:   0 SP: 999 	lw t0, sp, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   6 PC:   4/0 ADDR: 999 MEM_OUT:   4 T0:   4 T1:   0 T2:   0 T3:   0 SP: 999 	addi sp, sp, -1
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   7 PC:   5/0 ADDR: 999 MEM_OUT:   4 T0:   4 T1:   0 T2:   0 T3:   0 SP: 998 	sw sp, t0, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   8 PC:   5/1 ADDR: 998 MEM_OUT:   0 T0:   4 T1:   0 T2:   0 T3:   0 SP: 998 	sw sp, t0, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:   9 PC:   6/0 ADDR: 998 MEM_OUT:   4 T0:   4 T1:   0 T2:   0 T3:   0 SP: 998 	addi t0, zero, 1
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  10 PC:   7/0 ADDR: 998 MEM_OUT:   4 T0:   1 T1:   0 T2:   0 T3:   0 SP: 998 	addi sp, sp, -1
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  11 PC:   8/0 ADDR: 998 MEM_OUT:   4 T0:   1 T1:   0 T2:   0 T3:   0 SP: 997 	sw sp, t0, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  12 PC:   8/1 ADDR: 997 MEM_OUT:   0 T0:   1 T1:   0 T2:   0 T3:   0 SP: 997 	sw sp, t0, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  13 PC:   9/0 ADDR: 997 MEM_OUT:   1 T0:   1 T1:   0 T2:   0 T3:   0 SP: 997 	lw t0, sp, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  14 PC:   9/1 ADDR: 997 MEM_OUT:   1 T0:   1 T1:   0 T2:   0 T3:   0 SP: 997 	lw t0, sp, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  15 PC:  10/0 ADDR: 997 MEM_OUT:   1 T0:   1 T1:   0 T2:   0 T3:   0 SP: 997 	addi sp, sp, 1
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  16 PC:  11/0 ADDR: 997 MEM_OUT:   1 T0:   1 T1:   0 T2:   0 T3:   0 SP: 998 	lw t1, sp, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  17 PC:  11/1 ADDR: 998 MEM_OUT:   4 T0:   1 T1:   0 T2:   0 T3:   0 SP: 998 	lw t1, sp, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  18 PC:  12/0 ADDR: 998 MEM_OUT:   4 T0:   1 T1:   4 T2:   0 T3:   0 SP: 998 	addi sp, sp, 1
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  19 PC:  13/0 ADDR: 998 MEM_OUT:   4 T0:   1 T1:   4 T2:   0 T3:   0 SP: 999 	add t0, t1, t0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  20 PC:  14/0 ADDR: 998 MEM_OUT:   4 T0:   5 T1:   4 T2:   0 T3:   0 SP: 999 	addi sp, sp, -1
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  21 PC:  15/0 ADDR: 998 MEM_OUT:   4 T0:   5 T1:   4 T2:   0 T3:   0 SP: 998 	sw sp, t0, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  22 PC:  15/1 ADDR: 998 MEM_OUT:   4 T0:   5 T1:   4 T2:   0 T3:   0 SP: 998 	sw sp, t0, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  23 PC:  16/0 ADDR: 998 MEM_OUT:   5 T0:   5 T1:   4 T2:   0 T3:   0 SP: 998 	lw t0, sp, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  24 PC:  16/1 ADDR: 998 MEM_OUT:   5 T0:   5 T1:   4 T2:   0 T3:   0 SP: 998 	lw t0, sp, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  25 PC:  17/0 ADDR: 998 MEM_OUT:   5 T0:   5 T1:   4 T2:   0 T3:   0 SP: 998 	addi sp, sp, 1
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  26 PC:  18/0 ADDR: 998 MEM_OUT:   5 T0:   5 T1:   4 T2:   0 T3:   0 SP: 999 	lw t1, sp, 0
  DEBUG   machine:simulation    STATE: NORMAL	TICK:  27 PC:  18/1 ADDR: 999 MEM_OUT:   4 T0:   5 T1:   4 T2:   0 T3:   0 SP: 999 	lw t1, sp, 0
  ...
  
  output_buffer_str:
  What is your name?
  Hello, Tom!
  output_buffer_num:
  [87, 104, 97, 116, 32, 105, 115, 32, 121, 111, 117, 114, 32, 110, 97, 109, 101, 63, 10, 72, 101, 108, 108, 111, 44, 32, 84, 111, 109, 33]
```
