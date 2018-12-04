# Expression syntax
Our arithmetic and logical expressions are infix-expressions and use the following [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form):
```
Expression --> (P | LogicEXP) (BinaryOP P)*

P --> variable | number | "(" Expression ")" | UnaryOP P | LogicEXP
BinaryOP --> "+" | "-" | "*" | "/"
UnaryOP --> "-" | "abs"

LogicEXP --> ("[" LP (LogicBinaryOP LP)* "]")*
LP --> variable | number | LogicUnaryOP LP | LogicEXP | "(" Expression ")"
LogicBinaryOP --> "&&" | "||" | "=="
LogicUnaryOP --> "!"
```

That is, we support arithmetic and logical expressions and it is the responsibility of the user not to mix both types in an invalid way.

# Conditional Effects
Each conditional effect is of the form `expr -> eff`, where *expr* is a logical expression (see above) and *eff* is one of the following (where *var* is a variable):
- *var*, corresponds to effect var=true,
- *!var*, corresponds to effect var=false,
- *var==i*, corresponds to effect var=i, where *i* is an integer

