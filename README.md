# Hindley-Milner Type Checker

A C++ implementation of a lexical analyzer, recursive-descent parser, and Hindley-Milner-style type inference/checking engine for a small imperative language.

## Overview

The program reads a program from standard input, parses global variable declarations and a statement body, infers and unifies types across expressions and statements, and either prints the resolved types of all variables or reports the first type mismatch encountered.

### Supported Language Features

- **Types:** `int`, `real`, `bool`, plus inferred type variables (`?` when unconstrained).
- **Declarations:** Optional global variable declarations (`x, y: int;`) and implicit variable declarations on first use.
- **Statements:** Assignments (`=`), `if`, `while`, and `switch`/`case` blocks.
- **Expressions (prefix notation):**
  - Unary: `!` (boolean negation)
  - Binary arithmetic: `+`, `-`, `*`, `/`
  - Binary relational: `>`, `>=`, `<`, `<=`, `==`, `<>` (`NOTEQUAL`)
  - Primaries: identifiers, integer literals (`NUM`), real literals (`REALNUM`), and boolean literals (`true`, `false`)

### Output Format

- **On success:** Prints each variable (or group of unified variables) and its inferred type, terminated by `#`, e.g.:
  ```text
  x: int #
  p1, p2: ? #
  ```
- **On type error:** Prints `TYPE MISMATCH <line_number> <constraint_code>` (e.g., `TYPE MISMATCH 3 C1`).

## Build & Run

Compile with `g++`:

```bash
g++ -std=c++11 inputbuf.cc lexer.cc -o a.out
```

Run on an input file via standard input:

```bash
./a.out < test.txt
```

## Testing

A test runner script ([test1.sh](test1.sh)) is provided to run `./a.out` against all test cases in `tests/` and diff the output against the corresponding `.expected` files:

```bash
bash test1.sh
```

## Project Layout

```text
inputbuf.h / inputbuf.cc   Buffered character stream with unget support
lexer.h / lexer.cc         Lexer, recursive-descent parser, symbol table, and type checker
test.txt                   Sample input program
test1.sh                   Bash test runner for the tests/ suite
tests/                     Test inputs (.txt) and expected outputs (.txt.expected)
derp/                      Additional test inputs and expected outputs
```
