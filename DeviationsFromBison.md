## Semantic Actions

Actions should contain JavaScript instead of C, naturally.

### Braces

If the action contains a brace character, use double braces around it:
```
nonterminal
    : TOKEN
        {{ $$ = '}'; }}
```

This also works:
```
nonterminal
    : TOKEN
        %{ $$ = '}'; %}
```

### Accessing values and location information

Normally, you’d have to use the position of the corresponding nonterminal or terminal in the production, prefixed by a dollar sign $, e.g.:
```
 exp:    ...
         | '(' exp ')'
             { $$ = $2; }
```
Now, you can also access the value by using the name of the nonterminal instead of its position, e.g.:
```
 exp:    ...
         | '(' exp ')'
             { $$ = $exp; }
```
If the rule is ambiguous (the nonterminal appears more than once,) append a number to the end of the nonterminal name to disambiguate the desired value:
```
 exp:    ...
         | exp '+' exp
             { $$ = $exp1 + $exp2; }
```
Association by name leads to a looser coupling (and is easier to grok.)

This also works for accessing location information:

```
 exp:    ...
         | '(' exp ')'
             { @$ = @exp; /* instead of @$ = $2 */ }
```