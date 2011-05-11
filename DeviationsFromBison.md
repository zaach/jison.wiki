## Lex Patterns

The Jisonlex pattern format is in most respects a superset of Flex’ format, with one exception:

### Retraction: Quoting Literals

Exact string patterns must be placed in quotes, e.g.:

Bad: `[0-9]+zomg`  
Good: `[0-9]+"zomg"`

### Additions

Because Jison uses JavaScript’s regular expression engine, it is possible to use some metacharacters that are not present in Flex patterns.

#### Negative Lookahead

Flex patterns support lookahead using `/`, Jison adds negative lookahead using `/!`.

#### Advanced Grouping Options

Jison supports as advanced grouping options

  * non-grouping brackets `(?:PATTERN)`,
  * positive lookahead `(?=PATTERN)` and
  * negative lookahead `(?!PATTERN)`.

## Semantic Actions

Actions should contain JavaScript instead of C, naturally.

### Braces

As of Jison v0.2.8, you no longer need to use double braces.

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