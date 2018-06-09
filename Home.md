# What is XP Compiler?

XP Compiler compiles future PHP to today's PHP. Kind of like the TypeScript of the PHP world.

It supports a large set of Hack, PHP 7.3, PHP 7.2, PHP 7.1 and PHP 7.0 but runs on anything >= PHP 5.6. Builtin features from newer PHP versions are translated to work with the currently executing runtime if necessary.

XP Compiler can be used in two ways: First of all, there is a command line tool, `xp compile`. Second, it plugs into the class loading mechanism and compiles code just in time - providing a seamless experience of writing code, saving, and running PHP.

## Features

| Table of contents |
|-|
| [Types](https://github.com/xp-framework/compiler/wiki#types) |
| [Annotations](https://github.com/xp-framework/compiler/wiki#annotations) |
| [Arrow functions](https://github.com/xp-framework/compiler/wiki#arrow-functions) |
| [Compact functions](https://github.com/xp-framework/compiler/wiki#compact-functions) |

### Types

We allow you to express types more concisely. On top of primitives, void, arrays, callables, iterables and value types supported in today's PHP it allows function types as well as array and map types:

```php
function cookies(string $header): array<Cookie> {
  // …
}
```

Explore the [type system](https://github.com/xp-framework/compiler/wiki/Type-system).

### Annotations

One of the most requested PHP features are annotations - or attributes. XP Compiler supports them using HHVM's attributes syntax:

```php
class FixtureTest extends TestCase {

  <<test>>
  public function can_create() {
    new Fixture();
  }
}
```

Continue reading the [overview of supported annotation features](https://github.com/xp-framework/compiler/wiki/Annotations)

### Arrow functions

Using arrow notation, you can shorten closures:

```php
$mul= function($a, $b) { return $a * $b; }
$mul= ($a, $b) ==> $a * $b;
```

All details on [arrow functions](https://github.com/xp-framework/compiler/wiki/Arrow-functions) can be found here.

### Compact functions

Because the `==>` operator essentially stands for *omit braces and return*, it will also work in function and method declarations:

```php
class Person {
  private $name;
  public function name(): string ==> $this->name;
}
```

This feature is unique to the XP Compiler and is described in the [XP Compact functions RFC](https://github.com/xp-framework/rfc/issues/241)  


