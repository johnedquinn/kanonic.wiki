# Kanonic Documentation

Welcome to the Kanonic documentation!

# Kanonic Grammar

To illustrate the Kanonic syntax, see the following example:
```knc
// File: SimpleLang.knc
// Author: Kanonic Team
// Description: An example kanonic file

/** CONFIG -- this is a comment **/

kanonic: {
  name: "SimpleLang";
  root: expr;
  package: "io.johnedquinn.simple";
};

/** TOKENS -- this is a comment **/

PLUS: "\+";
MINUS: "-";
IDENTIFIER: "[a-zA-Z]+";
INTEGER: "[0-9]+"; // This is also a comment

/** RULES -- this is a comment **/

expr
  : expr PLUS atomic --> exprPlus
  | expr MINUS atomic --> exprMinus
  ;

atomic
  : IDENTIFIER --> ident
  | INTEGER --> int
  ;
```

# Parser Configuration

Each Kanonic file (`*.knc`) contains a configuration object named `kanonic`. See the below
allowable attributes:

- `name`: the name of the language
- `root`: the root rule to use when parsing
- `package`: the package where the generated code will be placed

# Tokens

Each token name has the syntax of "[A-Z][A-Z_]+". Its values are regular expressions in the form of strings.

# Rules

Each top-level rule holds named variants of that rule. For example:
```knc
atomic
  : IDENTIFIER --> ident
  | INTEGER --> int
  ;
```

In the above example, `atomic` will generate, in Kotlin, a sealed class named `AtomicNode`. Its named variants will extend
`AtomicNode` and will be named by their annotation. In this example, the variants will be named `AtomicIdentNode` and
`AtomicIntNode`.

All rules and their variants should be named using camel-case.