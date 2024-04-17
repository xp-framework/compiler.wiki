The following table gives an overview of the current implementation status. The goal is to have check marks everywhere!

| Feature                                                                                     | PHP 7.0  | PHP 7.1  | PHP 7.2  | PHP 7.3  | PHP 7.4  | PHP 8.0  | PHP 8.1  | PHP 8.2  | PHP 8.3 |
| ------------------------------------------------------------------------------------------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- | ------- |
| **Future PHP?**                                                                             |          |          |          |          |          |          |          |          |         |
| • [new ... without parentheses](https://wiki.php.net/rfc/new_without_parentheses)           | ✔       | ✔      | ✔       | ✔       | ✔      | ✔       | ✔      | ✔       | ✔      |
| • [Typed class constants](https://wiki.php.net/rfc/typed_class_constants)                   | ✔(1)    | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   |
| • [Nullable casting](https://wiki.php.net/rfc/nullable-casting)                             | ✔       | ✔      | ✔       | ✔       | ✔      | ✔       | ✔      | ✔       | ✔      |
| • [Match without expression](https://wiki.php.net/rfc/match_expression_v2#allow_dropping_true) | ✔    | ✔      | ✔       | ✔       | ✔      | ✔       | ✔      | ✔       | ✔      |
| • [fn with block](https://wiki.php.net/rfc/arrow_functions_v2#multi-statement_bodies)       | ✔       | ✔      | ✔       | ✔       | ✔      | ✔       | ✔      | ✔       | ✔      |
|                                                                                             |          |          |          |          |          |          |         |          |          |
| **[Hack](https://docs.hhvm.com/hack/)**                                                     |          |          |          |          |          |          |         |          |          |
| • [Using statement / Disposables](https://docs.hhvm.com/hack/disposables/introduction)      | ✔       | ✔      | ✔       | ✔       | ✔      | ✔      |  ✔      | ✔       | ✔      |
| • [Function types](https://github.com/xp-framework/compiler/wiki/Type-system#functions)     | ✔(1)    | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   |
| • [Array and map types](https://github.com/xp-framework/compiler/wiki/Type-system#arrays)   | ✔(1)    | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   |
|                                                                                             |          |          |          |          |          |          |         |          |          |
| **[PHP 8.3](https://wiki.php.net/rfc#php_83)**                                              |          |          |          |          |          |          |         |          |          |
| • [Marking overridden methods](https://wiki.php.net/rfc/marking_overriden_methods)          | ✔       | ✔      | ✔       | ✔       | ✔      | ✔       | ✔      | ✔       | *native* |
| • [Dynamic class constant fetch](https://wiki.php.net/rfc/dynamic_class_constant_fetch)     | ✔       | ✔      | ✔       | ✔       | ✔      | ✔       | ✔      | ✔       | *native* |
| • [Arbitrary static variable initializers](https://wiki.php.net/rfc/arbitrary_static_variable_initializers) | ✔ | ✔ | ✔  | ✔       | ✔      | ✔       | ✔      | ✔       | *native* |
|                                                                                             |          |          |          |          |          |          |         |          |          |
| **[PHP 8.2](https://wiki.php.net/rfc#php_82)**                                              |          |          |          |          |          |          |         |          |          |
| • [True type](https://wiki.php.net/rfc/true-type)                                           | ✔(6)    | ✔(6)   | ✔(6)    | ✔(6)    | ✔(6)   | ✔(6)   | ✔(6)    | *native* | *native* |
| • [False type](https://wiki.php.net/rfc/null-false-standalone-types)                        | ✔(6)    | ✔(6)   | ✔(6)    | ✔(6)    | ✔(6)   | ✔(6)   | ✔(6)    | *native* | *native* |
| • [Null type](https://wiki.php.net/rfc/null-false-standalone-types)                         | ✔(1)    | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   | ✔(1)   | ✔(1)    | *native* | *native* |
| • [Readonly classes](https://wiki.php.net/rfc/readonly_classes)                             | ✔       | ✔      | ✔       | ✔       | ✔      | ✔      | ✔       | *native* | *native* |
|                                                                                             |          |          |          |          |          |          |         |          |          |
| **[PHP 8.1](https://wiki.php.net/rfc#php_81)**                                              |          |          |          |          |          |          |         |          |          |
| • [Array unpacking with string keys](https://wiki.php.net/rfc/array_unpacking_string_keys)  | ✔       | ✔      | ✔       | ✔       | ✔      | ✔      | *native* | *native* | *native* |
| • [Readonly properties](https://wiki.php.net/rfc/readonly_properties_v2)                    | ✔       | ✔      | ✔       | ✔       | ✔      | ✔      | *native* | *native* | *native* |
| • [Pure intersection types](https://wiki.php.net/rfc/pure-intersection-types)               | ✔(1)    | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   | ✔(1)   | *native* | *native* | *native* |
| • [First-class callable syntax](https://wiki.php.net/rfc/first_class_callable_syntax)       | ✔       | ✔      | ✔       | ✔       | ✔      | ✔      | *native* | *native* | *native* |
| • [Never return type](https://wiki.php.net/rfc/noreturn_type)                               | ✔(5)    | ✔(5)   | ✔(5)    | ✔(5)    | ✔(5)   | ✔(5)   | *native* | *native* | *native* |
| • [New in initializers](https://wiki.php.net/rfc/new_in_initializers)                       | ✔(4)    | ✔(4)   | ✔(4)    | ✔(4)    | ✔(4)   | ✔(4)   | ✔(4)    | ✔(4)    | ✔(4)   |
| • [Enumerations](https://wiki.php.net/rfc/enumerations)                                     | ✔       | ✔      | ✔       | ✔       | ✔      | ✔      | *native* | *native* | *native* |
| • [Octal integer literal notation](https://wiki.php.net/rfc/explicit_octal_notation)        | ✔       | ✔      | ✔       | ✔       | ✔      | ✔      | *native* | *native* | *native* |
|                                                                                             |          |          |          |          |          |          |          |          |          |
| **[PHP 8.0](https://wiki.php.net/rfc#php_80)**                                              |          |          |          |          |          |          |          |          |          |
| • [Static return type](https://wiki.php.net/rfc/static_return_type)                         |          |          |          |          |          | *native* | *native* | *native* | *native* |
| • [Match expression](https://wiki.php.net/rfc/match_expression_v2)                          | ✔       | ✔      | ✔       | ✔       | ✔      | *native* | *native* | *native* | *native* |
| • [Named Arguments](https://wiki.php.net/rfc/named_params)                                  | ✔(3)    | ✔(3)   | ✔(3)    | ✔(3)    | ✔(3)   | *native* | *native* | *native* | *native* |
| • [Mixed type](https://wiki.php.net/rfc/mixed_type_v2)                                      | ✔(1)    | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   | *native* | *native* | *native* | *native* |
| • [Attributes / Annotations](https://github.com/xp-framework/compiler/wiki/Annotations)     | ✔       | ✔      | ✔       | ✔       | ✔      | ✔      | ✔      | ✔        | ✔       |
| • [Null-safe instance operator](https://wiki.php.net/rfc/nullsafe_operator)                 | ✔       | ✔      | ✔       | ✔       | ✔      | *native* | *native* | *native* | *native* |
| • [Constructor argument promotion](https://wiki.php.net/rfc/constructor_promotion)          | ✔       | ✔      | ✔       | ✔       | ✔      | *native* | *native* | *native* | *native* |
| • [Throw expressions](https://wiki.php.net/rfc/throw_expression)                            | ✔       | ✔      | ✔       | ✔       | ✔      | *native* | *native* | *native* | *native* |
| • [::class on objects](https://wiki.php.net/rfc/class_name_literal_on_object)               | ✔       | ✔      | ✔       | ✔       | ✔      | *native* | *native* | *native* | *native* |
| • [Union types](https://wiki.php.net/rfc/union_types_v2)                                    | ✔(1)    | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   | *native* | *native* | *native* | *native* |
| • [Arbitrary expression support for new](https://wiki.php.net/rfc/variable_syntax_tweaks)   | ✔       | ✔      | ✔       | ✔       | ✔      | *native* | *native* | *native* | *native* |
|                                                                                             |          |          |          |          |          |          |          |          |          |
| **[PHP 7.4](https://wiki.php.net/rfc#php_74)**                                              |          |          |          |          |          |          |          |          |          |
| • [Spread Operator in Array Expression](https://wiki.php.net/rfc/spread_operator_for_array) | ✔       | ✔      | ✔       | ✔       | *native* | *native* | *native* | *native* | *native* |
| • [Numeric Literal Separator](https://wiki.php.net/rfc/numeric_literal_separator)           | ✔       | ✔      | ✔       | ✔       | *native* | *native* | *native* | *native* | *native* |
| • [Arrow functions](https://wiki.php.net/rfc/arrow_functions_v2)                            | ✔       | ✔      | ✔       | ✔       | *native* | *native* | *native* | *native* | *native* |
| • [Property types](https://wiki.php.net/rfc/typed_properties_v2)                            | ✔(1)    | ✔(1)   | ✔(1)    | ✔(1)    | *native* | *native* | *native* | *native* | *native* |
|                                                                                             |          |          |          |          |          |          |          |          |          |
| **[PHP 7.3](https://wiki.php.net/rfc#php_73)**                                              |          |          |          |          |          |          |          |          |          |
| • [list() Reference Assignment](https://wiki.php.net/rfc/list_reference_assignment)         | ✔        | ✔        | ✔    | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Trailing commas in function calls](https://wiki.php.net/rfc/trailing-comma-function-calls) | ✔        | ✔        | ✔  | *native* | *native* | *native* | *native* | *native* | *native* |
|                                                                                             |          |          |          |          |          |          |          |          |          |
| **[PHP 7.2](https://wiki.php.net/rfc#php_72)**                                              |          |          |          |          |          |          |          |          |          |
| • [Trailing commas in grouped namepaces](https://wiki.php.net/rfc/list-syntax-trailing-commas) | ✔      | ✔    | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Object type](https://wiki.php.net/rfc/object-typehint)                                   | ✔(1)   | ✔(1)   | *native*  | *native* | *native* | *native* | *native* | *native* |  *native* |
|                                                                                             |          |          |          |          |          |          |          |          |          |
| **[PHP 7.1](https://wiki.php.net/rfc#php_71)**                                              |          |          |          |          |          |          |          |          |          |
| • [Multiple catch](https://wiki.php.net/rfc/multiple-catch)                                 | ✔      | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Void](https://github.com/xp-framework/compiler/wiki/Type-system#void)                    | ✔(1)   | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Iterable](https://github.com/xp-framework/compiler/wiki/Type-system#iteration)           | ✔(1)   | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Constant modifiers](https://wiki.php.net/rfc/class_const_visibility)                     | ✔(1)   | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Short list syntax](https://wiki.php.net/rfc/short_list_syntax)                           | ✔      | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Allow specifying keys in list()](https://wiki.php.net/rfc/list_keys)                     | ✔      | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Nullabe types](https://wiki.php.net/rfc/nullable_types)                                  | ✔(1)   | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
|                                                                                             |          |          |          |          |          |          |          |          |          |
| **[PHP 7.0](https://wiki.php.net/rfc#php_70)**                                              |          |          |          |          |          |          |          |          |          |
| • [Unicode escape sequences](https://github.com/xp-framework/compiler/issues/38)            | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Grouped use](https://wiki.php.net/rfc/group_use_declarations)                            | ✔(2)    | ✔(2)   | ✔(2)    | ✔(2)    | ✔(2)    | ✔(2)    |✔(2)    |✔(2)     | ✔(2)    |
| • [Null coalesce (??)](https://wiki.php.net/rfc/isset_ternary)                              | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Comparison (<=>)](https://wiki.php.net/rfc/combined-comparison-operator)                 | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Scalar types](https://wiki.php.net/rfc/scalar_type_hints_v5)                             | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Return types](https://wiki.php.net/rfc/return_types)                                     | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Variable syntax](https://wiki.php.net/rfc/uniform_variable_syntax)                       | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Anonymous classes](https://wiki.php.net/rfc/anonymous_classes)                           | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Keywords as methods](https://wiki.php.net/rfc/context_sensitive_lexer)                   | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Generator "yield from"](https://wiki.php.net/rfc/generator-delegation)                   | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Generator return](https://wiki.php.net/rfc/generator-return-expressions)                 | *native* | *native* | *native*  | *native* | *native* | *native* | *native* | *native* | *native* |

Notes:

1. *Currently unchecked.*
2. *Namespaces are resolved by the compiler and emitted fully qualified.*
3. *Only in the correct order.*
4. *Except for class constants.*
5. *Emitted as `void`.*
6. *True and false types emitted as `bool`.*
