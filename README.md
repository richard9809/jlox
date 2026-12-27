# jlox: a Lox interpreter in Java

An interpreter for the Lox programming language, which I'm building by hand while working through [*Crafting Interpreters*](https://craftinginterpreters.com) by Robert Nystrom. It uses no parser generators or regex libraries.

**Status:** the scanner is complete. The parser is next.

## Why I'm building this

I'm a backend engineer, and I wanted to understand what happens between writing code and a machine running it. I'm typing and tracing each part myself, so that I can explain how it works and why it is designed that way.

## What works today

The scanner turns Lox source code into tokens. For example, this line:

```
var total = 12.5; // price
```

produces:

```
VAR var null
IDENTIFIER total null
EQUAL = null
NUMBER 12.5 12.5
SEMICOLON ; null
EOF  null
```

Each line shows the token type, the text as written, and its value, if it has one.

It handles:

- One- and two-character operators, such as `<` and `<=`
- Strings, including strings that span several lines
- Whole and decimal numbers
- Identifiers and all of Lox's reserved words
- Comments and whitespace
- Errors reported with line numbers, without stopping at the first one

## How it works

| File | Role |
|---|---|
| `Lox.java` | Entry point: runs a file or an interactive prompt, and reports errors |
| `Scanner.java` | Reads characters and groups them into tokens |
| `Token.java` | Holds a token's type, text, value and line number |
| `TokenType.java` | Lists every kind of token in Lox |

## Run it

You need a Java JDK, version 8 or later.

```bash
git clone https://github.com/richard9809/jlox.git
cd jlox
javac -d out $(find . -name "*.java")
```

Start the interactive prompt (press Control-D to exit):

```bash
java -cp out com.craftinginterpreters.lox.Lox
```

Or run a file:

```bash
java -cp out com.craftinginterpreters.lox.Lox path/to/script.lox
```

## What I've learned so far

- **Longest match wins.** `<=` must be one token, and `orchid` must be a name, not the keyword `or` followed by `chid`.
- **Look before you take.** The scanner can't step back, so it checks two characters ahead before treating a dot as a decimal point.
- **Small choices affect error messages.** A comment has to leave its newline unread, or every later error shows the wrong line number.
- **Real languages make different choices.** I looked through CPython's source and found a handwritten scanner alongside a parser generated from a grammar file.

## Roadmap

- [x] Scanner
- [ ] Syntax tree
- [ ] Parser
- [ ] Evaluating expressions
- [ ] Variables and control flow
- [ ] Functions and closures
- [ ] Classes and inheritance

## Credit

The design of Lox and the structure of this interpreter come from *Crafting Interpreters* by Robert Nystrom.

## About me

I'm Richard Ndisya, a backend engineer in San Jose, CA, with an M.S. in Computer Science. You can see my other work on [GitHub](https://github.com/richard9809).