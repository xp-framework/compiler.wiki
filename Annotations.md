XP Compiler supports annotations with [HHVM's attributes syntax](https://docs.hhvm.com/hack/attributes/introduction). Annotations can be placed on types, methods, fields as well as method parameters. 

## Basic syntax

The most simple form of an annotation is simply its name as a literal, e.g. `test`. Annotations may have a value, which is enclosed in braces, e.g. `author('Timm Friebe')`. Annotations are surrounded by `<<` and `>>`, and separated by commas.

```php
use unittest\actions\RuntimeVersion;
use unittest\TestCase;
use lang\IllegalArgumentException;

<<action(new RuntimeVersion('>=7.0'))>>
class URLTest extends TestCase {

  <<test>>
  public function can_create() {
    new URL('http://url');
  }

  <<test, expect(IllegalArgumentException::class>>
  public function cannot_create_with_malformed_scheme() {
    new URL('http:--');
  }
}
```

## Annotation values

The value inside an annotation can be any of the following:

* A primitive value
* An array
* A map
* A class constant, including the `::class` special constant
* A static member variable
* An instance creation expression, as seen above
* A function

## Parameter annotations

Parameter annotations are written inside the parameter list, and before the parameter they belong to:

```php
class Synchronize extends Command {

  public function __construct(<<inject(['name' => 'api.url'])>> string $url) {
     // …
  }
}
```

## Further reading

### XP RFCs:

* https://github.com/xp-framework/rfc/issues/16 (Original XP annotations RFC)
* https://github.com/xp-framework/rfc/issues/218 (Parameter annotations)

### PHP RFC:

* https://wiki.php.net/rfc/simple-annotations (Draft)
* https://wiki.php.net/rfc/attributes (Declined)
