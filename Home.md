# What is XP Compiler?

XP Compiler compiles future PHP to today's PHP. Kind of like the TypeScript of the PHP world.

As an example, the following code uses Hack, PHP 7.3, PHP 7.2, PHP 7.1 and PHP 7.0 features but runs on anything >= PHP 5.6. Builtin features from newer PHP versions are translated to work with the currently executing runtime if necessary.

```php
<?php // In a file "HelloWorld.php"

use util\cmd\Console;
use lang\Type;

<<author('Timm Friebe')>>
class HelloWorld {
  public const GREETING = 'Hello';

  public static function main(array<string> $args): void {
    $greet= ($to, $from) ==> self::GREETING.' '.$to.' from '.$from;
    $author= Type::forName(self::class)->getAnnotation('author');

    Console::writeLine($greet($args[0] ?? 'World', $author));
  }
}
```
