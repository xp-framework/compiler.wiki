The following table gives an overview of the current implementation status. The goal is to have check marks everywhere!

| Feature                                                                                     | PHP 7.4  | PHP 8.0  | PHP 8.1  | PHP 8.2  | PHP 8.3 | PHP 8.4 | PHP 8.5 | PHP 8.6  |
| ------------------------------------------------------------------------------------------- | -------- | -------- | -------- | -------- | ------- | ------- | ------- | -------- |
| **Future PHP?**                                                                             |          |          |          |          |         |         |         |          |
| • [Nullable casting](https://wiki.php.net/rfc/nullable-casting)                             | ✔      | ✔       | ✔      | ✔       | ✔      | ✔      | ✔      | ✔      |
| • [Match without expression](https://wiki.php.net/rfc/match_expression_v2#allow_dropping_true) | ✔   | ✔       | ✔      | ✔       | ✔      | ✔      | ✔      | ✔      |
| • [fn with block](https://wiki.php.net/rfc/arrow_functions_v2#multi-statement_bodies)       | ✔      | ✔       | ✔      | ✔       | ✔      | ✔      | ✔      | ✔      |
|                                                                                             |          |          |         |          |          |         |         |          |
| **[Hack](https://docs.hhvm.com/hack/)**                                                     |          |          |         |          |          |         |         |          |
| • [Using statement / Disposables](https://docs.hhvm.com/hack/disposables/introduction)      | ✔      | ✔      |  ✔      | ✔       | ✔      | ✔      | ✔      | ✔      |
| • [Function types](https://github.com/xp-framework/compiler/wiki/Type-system#functions)     | ✔(1)   | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   | ✔(1)   | ✔(1)   | ✔(1)   |
| • [Array and map types](https://github.com/xp-framework/compiler/wiki/Type-system#arrays)   | ✔(1)   | ✔(1)   | ✔(1)    | ✔(1)    | ✔(1)   | ✔(1)   | ✔(1)   | ✔(1)   |
|                                                                                             |          |          |         |          |          |         |          |         |
| **[PHP 8.6](https://wiki.php.net/rfc#php_86)**                                              |          |          |         |          |          |         |          |         |
| • [Partial Function Application](https://wiki.php.net/rfc/partial_function_application_v2)  | ✔      | ✔       | ✔      | ✔       | ✔      | ✔      | ✔      | ✔      |
|                                                                                             |          |          |         |          |          |         |          |         |
| **[PHP 8.5](https://wiki.php.net/rfc#php_85)**                                              |          |          |         |          |          |         |          |         |
| • [Pipe operator v3](https://wiki.php.net/rfc/pipe-operator-v3)                             | ✔      | ✔       | ✔      | ✔       | ✔      | ✔      | *native*  | *native* |
| • [Final Property Promotion](https://wiki.php.net/rfc/final_promotion)                      | ✔      | ✔       | ✔      | ✔       | ✔      | ✔      | ✔       | ✔      |
| • [Support Closures in constant expressions](https://wiki.php.net/rfc/closures_in_const_expr) | ✔    | ✔       | ✔      | ✔       | ✔      | ✔      | ✔       | ✔      |
|                                                                                             |          |          |         |          |          |         |          |          |
| **[PHP 8.4](https://wiki.php.net/rfc#php_84)**                                              |          |          |         |          |          |         |          |          |
| • [Asymmetric visibility](https://wiki.php.net/rfc/asymmetric-visibility-v2)                | ✔(6)   | ✔(6)   | ✔(6)    | ✔(6)    | ✔(6)   | *native* | *native* | *native* |
| • [new ... without parentheses](https://wiki.php.net/rfc/new_without_parentheses)           | ✔      | ✔       | ✔      | ✔       | ✔      | ✔      | ✔       | ✔       |
| • [Property hooks](https://wiki.php.net/rfc/property-hooks)                                 | ✔(6)   | ✔(6)   | ✔(6)    | ✔(6)    | ✔(6)   | *native* | *native* | *native* |
|                                                                                             |          |          |         |          |          |         |           |          |
| **[PHP 8.3](https://wiki.php.net/rfc#php_83)**                                              |          |          |         |          |          |         |           |          |
| • [Typed class constants](https://wiki.php.net/rfc/typed_class_constants)                   | ✔(1)   | ✔(1)   | ✔(1)    | ✔(1)    | *native* | *native* | *native* | *native* |
| • [Marking overridden methods](https://wiki.php.net/rfc/marking_overriden_methods)          | ✔      | ✔       | ✔      | ✔       | *native* | *native* | *native* | *native* |
| • [Dynamic class constant fetch](https://wiki.php.net/rfc/dynamic_class_constant_fetch)     | ✔      | ✔       | ✔      | ✔       | *native* | *native* | *native* | *native* |
| • [Arbitrary static variable initializers](https://wiki.php.net/rfc/arbitrary_static_variable_initializers) | ✔ | ✔      | ✔       | *native* | *native* | *native* | *native* | *native* |
|                                                                                             |          |          |         |          |          |          |          |          |
| **[PHP 8.2](https://wiki.php.net/rfc#php_82)**                                              |          |          |         |          |          |          |          |          |
| • [True type](https://wiki.php.net/rfc/true-type)                                           | ✔(5)   | ✔(5)   | ✔(5)    | *native* | *native* | *native* | *native* | *native* |
| • [False type](https://wiki.php.net/rfc/null-false-standalone-types)                        | ✔(5)   | ✔(5)   | ✔(5)    | *native* | *native* | *native* | *native* | *native* |
| • [Null type](https://wiki.php.net/rfc/null-false-standalone-types)                         | ✔(1)   | ✔(1)   | ✔(1)    | *native* | *native* | *native* | *native* | *native* |
| • [Readonly classes](https://wiki.php.net/rfc/readonly_classes)                             | ✔      | ✔      | ✔       | *native* | *native* | *native* | *native* | *native* |
|                                                                                             |          |          |         |          |          |          |          |          |
| **[PHP 8.1](https://wiki.php.net/rfc#php_81)**                                              |          |          |         |          |          |          |          |          |
| • [Array unpacking with string keys](https://wiki.php.net/rfc/array_unpacking_string_keys)  | ✔      | ✔      | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Readonly properties](https://wiki.php.net/rfc/readonly_properties_v2)                    | ✔      | ✔      | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Pure intersection types](https://wiki.php.net/rfc/pure-intersection-types)               | ✔(1)   | ✔(1)   | *native* | *native* | *native* | *native* | *native* | *native* |
| • [First-class callable syntax](https://wiki.php.net/rfc/first_class_callable_syntax)       | ✔      | ✔      | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Never return type](https://wiki.php.net/rfc/noreturn_type)                               | ✔(4)   | ✔(4)   | *native* | *native* | *native* | *native* | *native* | *native* |
| • [New in initializers](https://wiki.php.net/rfc/new_in_initializers)                       | ✔(3)   | ✔(3)   | ✔(3)    | ✔(3)    | ✔(3)   | ✔(3)   | ✔(3)    | ✔(3)    |
| • [Enumerations](https://wiki.php.net/rfc/enumerations)                                     | ✔      | ✔      | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Octal integer literal notation](https://wiki.php.net/rfc/explicit_octal_notation)        | ✔      | ✔      | *native* | *native* | *native* | *native* | *native* | *native* |
|                                                                                             |          |          |          |          |          |          |          |          |
| **[PHP 8.0](https://wiki.php.net/rfc#php_80)**                                              |          |          |          |          |          |          |          |          |
| • [Static return type](https://wiki.php.net/rfc/static_return_type)                         |          | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Match expression](https://wiki.php.net/rfc/match_expression_v2)                          | ✔      | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Named Arguments](https://wiki.php.net/rfc/named_params)                                  | ✔(2)   | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Mixed type](https://wiki.php.net/rfc/mixed_type_v2)                                      | ✔(1)   | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Attributes / Annotations](https://github.com/xp-framework/compiler/wiki/Annotations)     | ✔      | ✔      | ✔      | ✔        | ✔       | ✔       | ✔      | ✔       |
| • [Null-safe instance operator](https://wiki.php.net/rfc/nullsafe_operator)                 | ✔      | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Constructor argument promotion](https://wiki.php.net/rfc/constructor_promotion)          | ✔      | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Throw expressions](https://wiki.php.net/rfc/throw_expression)                            | ✔      | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [::class on objects](https://wiki.php.net/rfc/class_name_literal_on_object)               | ✔      | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Union types](https://wiki.php.net/rfc/union_types_v2)                                    | ✔(1)   | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Arbitrary expression support for new](https://wiki.php.net/rfc/variable_syntax_tweaks)   | ✔      | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
|                                                                                             |          |          |          |          |          |          |          |          |
| **[PHP 7.4](https://wiki.php.net/rfc#php_74)**                                              |          |          |          |          |          |          |          |          |
| • [Spread Operator in Array Expression](https://wiki.php.net/rfc/spread_operator_for_array) | *native* | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Numeric Literal Separator](https://wiki.php.net/rfc/numeric_literal_separator)           | *native* | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Arrow functions](https://wiki.php.net/rfc/arrow_functions_v2)                            | *native* | *native* | *native* | *native* | *native* | *native* | *native* | *native* |
| • [Property types](https://wiki.php.net/rfc/typed_properties_v2)                            | *native* | *native* | *native* | *native* | *native* | *native* | *native* | *native* |

Notes:

1. *Currently unchecked.*
2. *Only in the correct order.*
3. *Except for class constants.*
4. *Emitted as `void`.*
5. *True and false types emitted as `bool`.*
6. *Limited in inheritance due to being emulated, see xp-framework/compiler#166*
