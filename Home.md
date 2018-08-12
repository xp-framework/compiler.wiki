# What is XP Compiler?

XP Compiler compiles future PHP to today's PHP. Kind of like the [Babel](https://babeljs.io/
) of the PHP world.

It supports a large set of Hack, PHP 7.3, PHP 7.2, PHP 7.1 and PHP 7.0 but runs on anything >= PHP 5.6. Builtin features from newer PHP versions are translated to work with the currently executing runtime if necessary.

XP Compiler can be used in two ways: First of all, there is a command line tool, `xp compile`. Second, it plugs into the class loading mechanism and compiles code just in time - providing a seamless experience of writing code, saving, and running PHP.

## Features

Some features from newer PHP versions as well as Hack language are still missing. The goal, however, is to have all features implemented - with the exception of where Hack's direction conflicts with PHP! An overview can be seen [on this Wiki page](https://github.com/xp-framework/compiler/wiki/Implementation-status).

| Table of contents | |
|-|-|
| [Types](https://github.com/xp-framework/compiler/wiki#types) | [Operators](https://github.com/xp-framework/compiler/wiki#operators) |
| [Annotations](https://github.com/xp-framework/compiler/wiki#annotations) | [Trailing commas](https://github.com/xp-framework/compiler/wiki#trailing-commas) |
| [Arrow functions](https://github.com/xp-framework/compiler/wiki#arrow-functions) | [Anonymous classes](https://github.com/xp-framework/compiler/wiki#anonymous-classes) |
| [Compact functions](https://github.com/xp-framework/compiler/wiki#compact-functions) | [New dereferencing without braces](https://github.com/xp-framework/compiler/wiki#new-dereferencing-without-braces) |
| [Constructor argument promotion](https://github.com/xp-framework/compiler/wiki#constructor-argument-promotion) | [Multiple catches](https://github.com/xp-framework/compiler/wiki#multiple-catches) |
| [Using statement](https://github.com/xp-framework/compiler/wiki#using-statement) | [Constant modifiers](https://github.com/xp-framework/compiler/wiki#constant-modifiers) |
| [Null-safe instance operator](https://github.com/xp-framework/compiler/wiki#null-safe-instance-operator) | [Short list syntax](https://github.com/xp-framework/compiler/wiki#short-list-syntax) |
| [Unicode escapes](https://github.com/xp-framework/compiler/wiki#unicode-escapes) | [Splat operator in arrays](https://github.com/xp-framework/compiler/wiki#splat-operator-in-arrays) |
| [Throw expressions](https://github.com/xp-framework/compiler/wiki#throw-expressions) | [Casting](https://github.com/xp-framework/compiler/wiki#casting) |

* * * 

### Types

We allow you to express types more concisely. On top of primitives, void, arrays, callables, iterables, objects and value types supported in today's PHP it allows nullable, function and union types, mixed, as well as array and map types:

```php
function cookies(string $header): array<Cookie> {
  // …
}
```

On top of this, [property type hints](https://wiki.php.net/rfc/property_type_hints) are supported:

```php
class Person {
  private string $name;
}
```

Explore the [type system](https://github.com/xp-framework/compiler/wiki/Type-system).

* * * 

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

* * * 

### Arrow functions

Using arrow notation, you can shorten closures:

```php
$mul= function($a, $b) { return $a * $b; }
$mul= ($a, $b) ==> $a * $b;
```

All details on [arrow functions](https://github.com/xp-framework/compiler/wiki/Arrow-functions) can be found here.

* * * 

### Compact functions

Because the `==>` operator essentially stands for *omit braces and return*, it will also work in function and method declarations:

```php
class Person {
  private string $name;
  public function name(): string ==> $this->name;
}
```

This feature is unique to the XP Compiler (not found in PHP or Hack Language) and is described in the [XP Compact functions RFC](https://github.com/xp-framework/rfc/issues/241). See also C#'s [Expression-bodied members](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/expression-bodied-members).

* * * 

### Constructor argument promotion

Another way to shorten your code is to use constructor argument promotion. It replaces the declaration of a member and its initialization via the constructor with a single keyword:

```php
class Connection {
  public function __construct(private URL $url) { }
  public function url() ==> $this->url;
}
```

This feature comes from [Hack language](https://docs.hhvm.com/hack/other-features/constructor-parameter-promotion)

* * * 

### Using statement

Another HHVM / Hack feature supported by XP Compiler is the `using` statement. You might know this from C#, or as "try with resources" from Java. It integrates with both the `Disposabe` interface as well as XP's `lang.Closeable`.

```php
using ($c= new Connection($url)) {
  …
} // $c->close() called automatically
```

See [Using statement / Disposables](https://docs.hhvm.com/hack/disposables/introduction) for details.

* * * 

### Null-safe instance operator

Null handling can be tedious. XP Compiler supports the `?->` operator, which accesses instance members like `->`, but only if the expression on the left-hand side is not null.

```php
$name= $list->first()?->name() ?? '(no name)';
```

See also the [Null-safe instance operator](https://docs.hhvm.com/hack/operators/null-safe) documentation.

* * * 

### Operators

Besides the null-safe operator, XP Compiler also supports:

* [Null coalesce](https://wiki.php.net/rfc/isset_ternary) - `??`
* [Comparison](https://wiki.php.net/rfc/combined-comparison-operator) - `<=>`

These work natively in PHP 7 and above, while being simulated in PHP 5.6

* * * 

### Trailing commas

Trailing commas are allowed in all places PHP 7.3 supports them:

* Arrays and maps - this has worked in PHP for a long time
* Function calls - `$f(1, 2, )`, see [this RFC](https://wiki.php.net/rfc/trailing-comma-function-calls)
* Grouped use statements - `use lang\{Value, CommandLine, }`, see [here](https://wiki.php.net/rfc/list-syntax-trailing-commas)

* * * 

### Anonymous classes

This PHP feature is supported natively in all PHP 7 versions including HHVM, and simulated with the XP class loader in PHP 5.6:

```php
$instance= new class() implements Runnable {
  public function run() { … }
};
```

See https://wiki.php.net/rfc/anonymous_classes

* * * 

### New dereferencing without braces

Because of the way the XP Compiler is implemented, dereferencing from an instance creation expression can be done without the need to put it inside braces:

```php
$string= new Date()->toString();
```

Of course, surrounding it with braces also works!

* * * 

### Multiple catches

Sometimes, it is necessary to handle unrelated exceptions in the same manner:

```php
try {
  // ...
} catch (IllegalArgumentException | FormatException $e) {
  $log->warn($e);
  // ...
}
```

This [PHP 7.1 feature](https://wiki.php.net/rfc/multiple-catch) is simulated on PHP 7.0 and PHP 5.6. In addition, XP compiler also supports omitting the types in order to catch all exceptions (`try { … } catch ($e) { … }`).

* * * 

### Constant modifiers

Class constants can have a public, private or protected modifier since PHP 7.1:

```php
class FixtureTest extends TestCase {
  private const SERVER = 'http://test.url/';

  // ...
}
```

See https://wiki.php.net/rfc/class_const_visibility

* * * 

### Short list syntax

Consistent with short array syntax, you can now also use a shorter form of `list()`:

```php
[$localpart, $domain]= explode('@', $mail);
```

This was [introduced in PHP 7.1](https://wiki.php.net/rfc/short_list_syntax) and will be rewritten in older PHP versions.

* * * 

### Unicode escapes

This PHP 7.0 feature now also works in PHP 5.6

```php
$str= "\u{1F602}"; // 😂
```

See https://wiki.php.net/rfc/unicode_escape

* * * 

### Throw expressions

With XP Compiler, `throw` can be used inside ternary (?:) and null-coalesce (??) operators as well as inside lambda expressions and compact function syntax.

```php
$command= $args ? $args[0] : throw new IllegalArgumentException('Argument expected');

class Test {
  public function invoke() ==> throw new MethodNotImplementedException(__METHOD__);
}
```

This feature is unique to XP Compiler and neither present in PHP nor HHVM. It is inspired by C# 7.0 and an open JavaScript proposal, as well as Kotlin.

* * * 

### Splat operator in arrays

Instead of having to write `array_merge()`, the XP Compiler will allow using the `...` operator inside arrays:

```php
$commandLine= ['xp', Splat::class, ...$args];

// same as:
$commandLine= array_merge(['xp', Splat::class], $args);
```

This feature was drafted as a PHP RFC at https://wiki.php.net/rfc/additional-splat-usage

* * * 

### Casting

All types in the [type system](https://github.com/xp-framework/compiler/wiki/Type-system) can also be cast to. The following all also work in PHP:

```php
$i= (int)"123";     // 123
$s= (string)$name;  // string, invokes __toString() if object, coerces otherwise
$a= (array)$value;  // array, objects' properties, an empty array for NULL, [$value]
```

On top of this, XP Compiler supports value type casts:

```php
$h= (Handle)$h;     // invokes cast($h, Handle::class)
```

Also, [casting to nullable types](https://github.com/xp-framework/compiler/issues/55) work out of the box:

```php
$i= (?int)null;     // null
$h= (?Handle)$h;    // null or an instance of Handle
```