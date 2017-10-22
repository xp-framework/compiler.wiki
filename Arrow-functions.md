# Arrow functions

Arrow functions are shorter than function expressions and automatically capture variables from the containing scope without the need for an explicit `use` clause.

## Basic syntax

```php
(param1, param2, ... paramN) ==> expression
(param1, param2, ... paramN): returnType ==> expression

// Empty parameter lists are expressed by a pair of parentheses
() ==> expression
(): returnType ==> expression

// Parentheses are optional if there is only one parameter and no return type
param ==> expression
```

## Motivation

Arrow functions allow for shorter and more concise syntax.

```php
$materials->map(function($m) { return $m->length(); });

$materials->map($m ==> $m->length());
```

## See also

* [Hack lambdas](https://docs.hhvm.com/hack/operators/lambda)
* [PHP RFC: Arrow functions](https://wiki.php.net/rfc/arrow_functions)