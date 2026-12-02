# Backus–Naur Form (BNF) Examples

These examples follow the handwritten notes, Grammars 3.2–3.4 (numbered Examples 3.2–3.4 in the textbook) and the if-else grammar. Following Sebesta, *Concepts of Programming Languages* (12th ed.), Chapter 3, production rules use `→` and derivation steps use `=>`. Parse trees are represented as indented text. Crossed-out attempts are omitted or described separately.

## 1. Grammar 3.2 — Assignment Grammar

### Grammar

```bnf
<assign> → <id> = <expr>
<id>     → A | B | C
<expr>   → <id> + <expr>
           | <id> * <expr>
           | (<expr>)
           | <id>
```

### Example: `A = B * (A + C)`

Leftmost derivation:

```text
<assign>
=> <id> = <expr>
=> A = <expr>
=> A = <id> * <expr>
=> A = B * <expr>
=> A = B * (<expr>)
=> A = B * (<id> + <expr>)
=> A = B * (A + <expr>)
=> A = B * (A + <id>)
=> A = B * (A + C)
```

Parse tree:

```text
<assign>
├── <id>
│   └── A
├── =
└── <expr>
    ├── <id>
    │   └── B
    ├── *
    └── <expr>
        ├── (
        ├── <expr>
        │   ├── <id>
        │   │   └── A
        │   ├── +
        │   └── <expr>
        │       └── <id>
        │           └── C
        └── )
```

### Example: `A = B + C * A`

Leftmost derivation:

```text
<assign>
=> <id> = <expr>
=> A = <expr>
=> A = <id> + <expr>
=> A = B + <expr>
=> A = B + <id> * <expr>
=> A = B + C * <expr>
=> A = B + C * <id>
=> A = B + C * A
```

Rightmost derivation:

```text
<assign>
=> <id> = <expr>
=> <id> = <id> + <expr>
=> <id> = <id> + <id> * <expr>
=> <id> = <id> + <id> * <id>
=> <id> = <id> + <id> * A
=> <id> = <id> + C * A
=> <id> = B + C * A
=> A = B + C * A
```

Parse tree for the leftmost derivation:

```text
<assign>
├── <id>
│   └── A
├── =
└── <expr>
    ├── <id>
    │   └── B
    ├── +
    └── <expr>
        ├── <id>
        │   └── C
        ├── *
        └── <expr>
            └── <id>
                └── A
```

Parse tree for the rightmost derivation:

```text
<assign>
├── <id>
│   └── A
├── =
└── <expr>
    ├── <id>
    │   └── B
    ├── +
    └── <expr>
        ├── <id>
        │   └── C
        ├── *
        └── <expr>
            └── <id>
                └── A
```

Both derivations produce identical parse trees, corresponding to `B + (C * A)`. The grammar is unambiguous because its production rules uniquely determine the parse tree of every valid statement, but it does not generally enforce conventional operator precedence.

### Limitation: `B = (A * B) + (C * B)`

Grammar 3.2 cannot generate this statement. The left operand of `+` must be an `<id>`, not a parenthesized expression.

## 2. Grammar 3.3 — Ambiguous Expression Grammar

```bnf
<assign> → <id> = <expr>
<id>     → A | B | C
<expr>   → <expr> + <expr>
           | <expr> * <expr>
           | (<expr>)
           | <id>
```

### Example: `A = B + C * A`

Leftmost derivation:

```text
<assign>
=> <id> = <expr>
=> A = <expr>
=> A = <expr> + <expr>
=> A = <id> + <expr>
=> A = B + <expr>
=> A = B + <expr> * <expr>
=> A = B + <id> * <expr>
=> A = B + C * <expr>
=> A = B + C * <id>
=> A = B + C * A
```

Rightmost derivation:

```text
<assign>
=> <id> = <expr>
=> <id> = <expr> * <expr>
=> <id> = <expr> * <id>
=> <id> = <expr> * A
=> <id> = <expr> + <expr> * A
=> <id> = <expr> + <id> * A
=> <id> = <expr> + C * A
=> <id> = <id> + C * A
=> <id> = B + C * A
=> A = B + C * A
```

### Two parse trees

First interpretation: `B + (C * A)`.

```text
<assign>
├── <id> → A
├── =
└── <expr>
    ├── <expr> → <id> → B
    ├── +
    └── <expr>
        ├── <expr> → <id> → C
        ├── *
        └── <expr> → <id> → A
```

Second interpretation: `(B + C) * A`.

```text
<assign>
├── <id> → A
├── =
└── <expr>
    ├── <expr>
    │   ├── <expr> → <id> → B
    │   ├── +
    │   └── <expr> → <id> → C
    ├── *
    └── <expr> → <id> → A
```

The leftmost and rightmost derivations generate the same statement but produce two distinct parse trees. Therefore, the grammar is ambiguous.

### Example: `B = (A * B) + (C * B)`

Leftmost derivation:

```text
<assign>
=> <id> = <expr>
=> B = <expr>
=> B = <expr> + <expr>
=> B = (<expr>) + <expr>
=> B = (<expr> * <expr>) + <expr>
=> B = (<id> * <expr>) + <expr>
=> B = (A * <expr>) + <expr>
=> B = (A * <id>) + <expr>
=> B = (A * B) + <expr>
=> B = (A * B) + (<expr>)
=> B = (A * B) + (<expr> * <expr>)
=> B = (A * B) + (<id> * <expr>)
=> B = (A * B) + (C * <expr>)
=> B = (A * B) + (C * <id>)
=> B = (A * B) + (C * B)
```

Rightmost derivation:

```text
<assign>
=> <id> = <expr>
=> <id> = <expr> + <expr>
=> <id> = <expr> + (<expr>)
=> <id> = <expr> + (<expr> * <expr>)
=> <id> = <expr> + (<expr> * <id>)
=> <id> = <expr> + (<expr> * B)
=> <id> = <expr> + (<id> * B)
=> <id> = <expr> + (C * B)
=> <id> = (<expr>) + (C * B)
=> <id> = (<expr> * <expr>) + (C * B)
=> <id> = (<expr> * <id>) + (C * B)
=> <id> = (<expr> * B) + (C * B)
=> <id> = (<id> * B) + (C * B)
=> <id> = (A * B) + (C * B)
=> B = (A * B) + (C * B)
```

Parse tree:

```text
<assign>
├── <id> → B
├── =
└── <expr>
    ├── <expr>
    │   ├── (
    │   ├── <expr>
    │   │   ├── <expr> → <id> → A
    │   │   ├── *
    │   │   └── <expr> → <id> → B
    │   └── )
    ├── +
    └── <expr>
        ├── (
        ├── <expr>
        │   ├── <expr> → <id> → C
        │   ├── *
        │   └── <expr> → <id> → B
        └── )
```

## 3. Grammar 3.4 — Unambiguous Grammar with Operator Precedence

```bnf
<assign> → <id> = <expr>
<id>     → A | B | C
<expr>   → <expr> + <term> | <term>
<term>   → <term> * <factor> | <factor>
<factor> → (<expr>) | <id>
```

### Example: `A = B + C * A`

Leftmost derivation:

```text
<assign>
=> <id> = <expr>
=> A = <expr>
=> A = <expr> + <term>
=> A = <term> + <term>
=> A = <factor> + <term>
=> A = <id> + <term>
=> A = B + <term>
=> A = B + <term> * <factor>
=> A = B + <factor> * <factor>
=> A = B + <id> * <factor>
=> A = B + C * <factor>
=> A = B + C * <id>
=> A = B + C * A
```

Rightmost derivation:

```text
<assign>
=> <id> = <expr>
=> <id> = <expr> + <term>
=> <id> = <expr> + <term> * <factor>
=> <id> = <expr> + <term> * <id>
=> <id> = <expr> + <term> * A
=> <id> = <expr> + <factor> * A
=> <id> = <expr> + <id> * A
=> <id> = <expr> + C * A
=> <id> = <term> + C * A
=> <id> = <factor> + C * A
=> <id> = <id> + C * A
=> <id> = B + C * A
=> A = B + C * A
```

Parse tree for the leftmost derivation:

```text
<assign>
├── <id>
│   └── A
├── =
└── <expr>
    ├── <expr>
    │   └── <term>
    │       └── <factor>
    │           └── <id>
    │               └── B
    ├── +
    └── <term>
        ├── <term>
        │   └── <factor>
        │       └── <id>
        │           └── C
        ├── *
        └── <factor>
            └── <id>
                └── A
```

Parse tree for the rightmost derivation:

```text
<assign>
├── <id>
│   └── A
├── =
└── <expr>
    ├── <expr>
    │   └── <term>
    │       └── <factor>
    │           └── <id>
    │               └── B
    ├── +
    └── <term>
        ├── <term>
        │   └── <factor>
        │       └── <id>
        │           └── C
        ├── *
        └── <factor>
            └── <id>
                └── A
```

Both derivations produce identical parse trees, corresponding to `B + (C * A)`.

The unsuccessful attempt in the notes starts with `<expr> => <term>` and then tries to introduce an unparenthesized addition. A `<term>` cannot generate that addition, so the derivation must instead begin with `<expr> => <expr> + <term>`.

Multiplication has higher precedence than addition. Both operators are left-associative in this grammar.

## 4. BNF Rules for If-Else Statements

### Ambiguous grammar

```bnf
<if_stmt> → if (<logic_expr>) <stmt>
            | if (<logic_expr>) <stmt> else <stmt>
```

The notes also use `then` to illustrate the abstract grammar. It is not a Java keyword. For the derivations below, use the equivalent illustrative notation:

```bnf
<if_stmt> → if <logic_expr> then <stmt>
            | if <logic_expr> then <stmt> else <stmt>
```

A `<stmt>` may itself be an `<if_stmt>`.

### Dangling else example

```java
if (done == true)
    if (denom == 0)
        quotient = 0;
    else
        quotient = num / denom;
```

Abstract statement:

```text
if <logic_expr> then if <logic_expr> then <stmt> else <stmt>
```

First derivation (else belongs to the inner if):

```text
<if_stmt>
=> if <logic_expr> then <stmt>
=> if <logic_expr> then <if_stmt>
=> if <logic_expr> then if <logic_expr> then <stmt> else <stmt>
```

Second derivation (else belongs to the outer if):

```text
<if_stmt>
=> if <logic_expr> then <stmt> else <stmt>
=> if <logic_expr> then <if_stmt> else <stmt>
=> if <logic_expr> then if <logic_expr> then <stmt> else <stmt>
```

Parse trees:

```text
<if_stmt>
├── if
├── <logic_expr>
├── then
└── <stmt>
    └── <if_stmt>
        ├── if
        ├── <logic_expr>
        ├── then
        ├── <stmt>
        ├── else
        └── <stmt>
```

```text
<if_stmt>
├── if
├── <logic_expr>
├── then
├── <stmt>
│   └── <if_stmt>
│       ├── if
│       ├── <logic_expr>
│       ├── then
│       └── <stmt>
├── else
└── <stmt>
```

Java associates the `else` with the nearest eligible unmatched `if`, corresponding to the first tree.

### Unambiguous grammar

```bnf
<stmt>      → <matched> | <unmatched>
<matched>   → if <logic_expr> then <matched> else <matched>
              | <non_if_stmt>
<unmatched> → if <logic_expr> then <stmt>
              | if <logic_expr> then <matched> else <unmatched>
```

`<non_if_stmt>` represents any non-if statement in the notes.

**Matched and unmatched statements.** A `<matched>` statement has no `if` waiting for an `else`. It can be a non-if statement, or an `if-else` whose two branches are both matched. An `<unmatched>` statement has at least one `if` still waiting for an `else`. That `if` can be the outer `if` itself or an `if` nested in a branch.

The key rule is that an `if` with an `else` must have a `<matched>` then-branch. If an inner `if` in that branch is still unmatched, the grammar cannot attach the `else` to the outer `if`. This is how the grammar pairs each `else` with the nearest eligible unmatched `if`.

Derivation of the same nested if statement:

```text
<stmt>
=> <unmatched>
=> if <logic_expr> then <stmt>
=> if <logic_expr> then <matched>
=> if <logic_expr> then if <logic_expr> then <matched> else <matched>
=> if <logic_expr> then if <logic_expr> then <non_if_stmt> else <matched>
=> if <logic_expr> then if <logic_expr> then <non_if_stmt> else <non_if_stmt>
```

Parse tree:

```text
<stmt>
└── <unmatched>
    ├── if
    ├── <logic_expr>
    ├── then
    └── <stmt>
        └── <matched>
            ├── if
            ├── <logic_expr>
            ├── then
            ├── <matched>
            │   └── <non_if_stmt>
            ├── else
            └── <matched>
                └── <non_if_stmt>
```

The alternative interpretation with the else attached to the outer if cannot be generated for this string: the outer if's then-branch would need to be matched, but the inner if without an else is unmatched.

---

Source: handwritten BNF Examples PDF, 15 pages. Derivation steps have been expanded where the notes combine substitutions; explanatory wording and tree formatting have been standardized for readability.
