# JS Standards

## Linting - Keep your code clean

Lint your code using JSHint. [CFPB-tailored ESLint options](https://github.com/cfpb/front-end/js-standards/.eslintrc) exist.

## Naming

- Functions, variables, methods, objects and instances should be named using `camelCase`.
- Constructors and prototypes should use `UpperCamelCase`.
- Symbolic constants should use `UPPERCASE`.

##Comments

- Single-line statements should use // and appear either directly above or beside the line they refer to.
- Multi-line comments should use the `/* ... */` format.
- No end of block comments, ya jerk.

## Best Practices

### Follow curly brace conventions

```javascript
// good
if ( foo ) {
  return foo;
}

// bad
if ( foo ) return foo;

```

### Use a default case in switch statements

Use a default case in switch statments, even when the default case is empty.

```javascript
// good
switch ( fruit ) {
  case "Apples":
    apples();
    break;
  case "Oranges":
    oranges();
    break;
  default:
    // empty
}

// bad
// good
switch ( fruit ) {
  case "Apples":
    apples();
    break;
  case "Oranges":
    oranges();
    break;
  
  // no default
}
```

## Blocked Scoped Variables

Variables should be used within the block in which there


### Equality

```javascript
=== !== ==
```

Unless you absolutely [know what you're doing](http://javascriptweblog.wordpress.com/2011/02/07/truth-equality-and-javascript/), favor the strict equals operator (===) over the standard equals operator (==).